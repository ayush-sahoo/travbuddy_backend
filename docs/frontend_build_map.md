# StayOS frontend build map

What a first-customer hotel PWA actually needs, measured against the real OpenAPI
surface rather than a guess. Generated 2026-12-02 from this repo at
`claude/wizardly-edison-ofzk08`.

The frontend itself is **not in this repository**. `DEPLOYING_STAYOS.md` points at
`Travbuddy_supply_os`, a Vite PWA deployed to the Vercel project `stayos-partner`,
consuming `VITE_API_BASE_URL`. That repo is absent here, so this document sizes a
rebuild.

---

## 1. Regenerating the spec

The spec is not committed; it is produced from the app. With StayOS mounted:

```bash
SUPABASE_URL=https://test.supabase.co \
SUPABASE_SERVICE_KEY=<jwt-shaped-string> \
SUPABASE_ANON_KEY=<jwt-shaped-string> \
SUPABASE_JWT_SECRET=test \
GCP_PROJECT=test APP_ENV=development \
ENABLE_HOTEL_OS=true EXPOSE_API_DOCS=true \
python -c "import json; from app.main import app; json.dump(app.openapi(), open('openapi.stayos.json','w'), indent=2)"
```

No database, Redis or real credentials are needed — the keys only have to be
JWT-shaped, because `supabase-py` validates their shape at client construction.
A snapshot is saved at `openapi.stayos.json` in the repo root.

Then generate the typed client:

```bash
npx openapi-typescript@7 openapi.stayos.json -o src/api.d.ts
```

Pair it with `openapi-fetch` for a runtime client that reuses those types. Do not
hand-write the client: there are 329 schemas.

**Totals with `ENABLE_HOTEL_OS=true`:** 280 paths, 324 operations, 329 schemas.
Of those, **177 operations** are StayOS (`/pms/*` and `/messaging/*`). The rest are
marketplace and travel routes that the amputation step deletes.

---

## 2. Auth model — this drives the navigation

Authorization does not appear in the spec (`security` is empty on every
operation) because it is enforced through FastAPI dependencies. It is real:

| Dependency | Ops |
| --- | --- |
| `Depends(require_member(<scope>))` | 145 |
| `Depends(require_agency)` | 6 |
| `Depends(require_user)` | 3 |

`require_member` is a factory taking a permission scope, and the scopes in use
are a ready-made navigation tree and a ready-made RBAC matrix:

| Scope | Ops | Scope | Ops |
| --- | --- | --- | --- |
| `rates` | 43 | `messaging` | 6 |
| `marketing` | 17 | `members` | 5 |
| `billing` | 12 | `tasks` | 3 |
| `frontdesk` | 11 | `folio` | 3 |
| `reports` | 9 | `agents` | 2 |
| | | `payouts`, `housekeeping` | 1 each |

Build the nav from these scopes and hide what the member cannot reach. Note
`rates` is by far the largest scope — inventory and pricing is the heaviest
screen group, not the inbox.

---

## 3. The architecture the backend already assumes

`GET /api/v1/pms/properties/{id}/sync?since=<cursor>` is a **delta-sync endpoint
designed for an offline-first PWA backed by IndexedDB.** Its docstring is explicit
and worth reading in full at `app/api/v1/pms/endpoint.py:894`. It returns:

- changed rows since a cursor,
- **tombstones for deletions** — because a merge can add and update but never
  remove, so a cancelled reservation would otherwise sit on an offline arrivals
  list forever,
- `fullResync`, set when the answer cannot be trusted to be complete (no cursor,
  truncated page, or a cursor older than the oldest retained tombstone) — the
  client must then discard its local copy rather than merge,
- `serverTime`, to send as the next `since`, so a front-desk PC with a fast clock
  cannot skip a window of changes.

**Consequence: do not build per-screen `useEffect` fetching.** The intended shape
is one sync loop into IndexedDB, with screens reading local state. A hotel front
desk on hotel wifi is exactly the environment this was built for. Fighting it
means reimplementing cache invalidation that the server already solved.

There is **no SSE or websocket** on the PMS surface (the only SSE in the repo is
on the retired reels pipeline). The inbox is poll-driven through `/sync`. Pick an
interval — a few seconds while the inbox is focused, longer in the background.

---

## 4. Surfaces

The 177 StayOS operations split into four frontends, not one. This is the single
most important planning fact: "build the StayOS UI" is really three UIs plus a
webhook surface with no UI at all.

| Surface | Ops | What it is | First release? |
| --- | --- | --- | --- |
| **A. Staff PWA** | 148 | The product. Breakdown below. | Partially |
| **B. Guest public site** | 15 | Hotel's own website, booking flow, web check-in | Thin version |
| **C. Agency B2B portal** | 6 | Travel-agent booking portal | **Defer entirely** |
| **D. Webhooks** | 8 | WhatsApp/Instagram/Razorpay callbacks | **No UI ever** |

### Surface A, by screen group

| Group | Ops | Schemas | First release? |
| --- | --- | --- | --- |
| A1. Front desk / Today | 20 | 22 | **Must have** |
| A2. Inventory & rates | 17 | 32 | **Must have** |
| A3. Conversations inbox | 10 | 14 | **Must have** |
| A4. Onboarding & channel setup | 22 | 28 | **Must have** |
| A5. Billing & plan | 11 | 21 | **Must have** if charging |
| A6. Settings & rules | 25 | — | Partial — ship defaults |
| A7. Analytics & owner copilot | 9 | 15 | Defer |
| A8. Marketing & growth | 23 | 25 | Defer |
| A9. Website builder | 10 | 13 | Defer |

**The first release is A1–A5: 80 operations, ~95 distinct schemas.** Not 160, and
not 25 as a first guess might suggest. A1–A5 plus a thin Surface B is roughly
**90 operations** of real UI work.

### Why each must-have is non-negotiable

- **A1 Front desk** — `/today`, reservation buckets (`arrivals`/`departures`/
  `inhouse`), check-in, check-out, folio get/post, payment links, registration
  cards, room status, tasks, night audit. This is the daily-use screen; without
  it there is no PMS.
- **A2 Inventory & rates** — room types, rooms, rate plans, rates, availability,
  quotes. Largest schema surface (32) and largest permission scope (43 ops). The
  AI agent cannot quote a guest if nobody has priced a room.
- **A3 Inbox** — conversations, messages, handler handoff (AI ↔ human), session
  state, escalations, and `agent-actions/{id}/decision`. **This is the product's
  differentiator and the smallest must-have at 10 ops / 14 schemas.** Build it
  first for the demo.
- **A4 Onboarding** — hotel creation, readiness checks, document extraction
  (`/extract/file`, `/extract/text`, `/extract/correct`), geolocation, media
  upload, activation, plus WhatsApp and Instagram channel connect. Unglamorous
  and unavoidable: a hotel that cannot finish setup never reaches A1.
- **A5 Billing** — plan subscribe/cancel/coupon, credit order and verify, usage
  meters, payment orders. Only needed if you charge from day one, but the
  backend spine is already complete, so skipping it wastes the strongest asset.

### What deferring buys you

A6–A9 plus Surface C is **64 operations, ~40% of the staff surface.** Marketing
(23 ops: ad campaigns, audiences, creator campaigns with payouts and attribution
touches) and the website builder (10 ops) are whole products in their own right.
Ship neither. For A6, seed sensible defaults server-side and expose only team
management and a couple of rules; the rest can be edited in the database for your
first three customers.

---

## 5. Honest effort estimate

For one competent frontend developer, assuming React + Vite + `openapi-fetch` +
TanStack Query over an IndexedDB sync layer:

| Work | Estimate |
| --- | --- |
| Project setup, typed client, auth, sync loop + IndexedDB | 1 week |
| A3 inbox (demo-ready slice) | 1 week |
| A1 front desk | 1.5 weeks |
| A2 inventory & rates | 1.5 weeks |
| A4 onboarding & channel connect | 1 week |
| A5 billing | 0.5 week |
| Surface B guest site, thin | 1 week |
| **Total** | **~7.5 weeks** |

The sync layer is the risk item: get it wrong and every screen inherits the bug.
Build it first, against `/sync`, and test it by deleting rows server-side and
confirming they leave the client.

Note that `app/services/pms/website_compose.py` (813 lines) already composes hotel
websites server-side deterministically, so Surface B may need less hand-built UI
than its 15 operations suggest — check what it emits before building pages.

---

## 6. Recommended order

1. **Typed client + sync layer + auth.** Nothing else is safe to build on.
2. **A3 inbox.** Smallest must-have, highest demo value. A WhatsApp message
   arriving and the AI answering it, with a human takeover button, is the sale.
3. **A4 onboarding.** You cannot get a real hotel into the system without it.
4. **A1 front desk**, then **A2 inventory & rates**.
5. **A5 billing**, once a hotel wants to pay.
6. **Surface B**, thin — booking confirmation and web check-in only.

Everything else waits for a customer to ask.

---

## Appendix — files

- `openapi.stayos.json` (repo root) — full spec snapshot, 280 paths.
- Route classification script and full per-route listing were generated in the
  session scratchpad; regenerate from the spec with the grouping rules in §4.
