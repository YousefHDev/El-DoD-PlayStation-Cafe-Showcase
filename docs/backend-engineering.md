# Backend Engineering

## API design

- REST over HTTP, JSON bodies, consistent error envelope.
- Mutating endpoints that clients may retry (network drops on LAN are common)
  accept idempotency keys; the server stores the key and the first response,
  replaying it on duplicate requests instead of double-executing.
- Domain events are emitted on commit and pushed to clients via Socket.IO, so
  the station board, session timers, and dashboards stay live without polling.
  The Socket.IO channel is authenticated alongside the REST API — clients must
  hold a valid JWT to subscribe to events.

## Pricing and money policy

All money is integer EGP — whole-pound amounts with no fractional currency —
and derived values use a defined rounding rule so totals never accumulate
floating-point error. Session pricing distinguishes **single-player** and
**multiplayer** modes; products carry their own prices; invoice totals are
computed server-side from stored prices — the client never supplies totals.
Session billing also enforces minimum-duration rules so very short sessions
are charged fairly.

## Session lifecycle

1. **Start** — a session binds to a station, records mode/player count/start
   time, and emits a station-occupied event.
2. **Adjust** — manual time corrections and power-outage compensation adjust
   the billed duration.
3. **End** — the session closes, an order/invoice is generated, and the
   station returns to available.

Sessions cannot silently leak across business days: closing a `BusinessDay`
validates that all sessions are ended and all invoices settled.

## Invoicing

- Invoice numbers come from the atomic `Counter` collection — safe under
  concurrent creation.
- Receipts are rendered in Arabic.
- Settled invoices are immutable; corrections are compensating entries, never
  edits — preserving historical financial integrity.

## Orders and payments

Orders group product lines (optionally against a session). Payments record
cash received against invoices/orders. Cash-only by design — no payment-gateway
complexity for a venue that settles in bills and coins.

## Idempotency

`IdempotencyKey` documents store the request fingerprint and the response.
A retry with the same key returns the recorded response; a retry with a
different body under the same key is rejected. This makes the API safe to
retry from an unstable LAN without double-charging or double-billing.

## Outbox pattern

Side effects that must not be lost (receipt finalization, event fan-out,
recovery tasks) are written to `OutboxEvent` in the same logical step as the
state change, then processed asynchronously. If the process dies between the
state commit and the side effect, the outbox entry survives and is replayed —
the classic transactional-outbox trade-off, applied where it matters.

## Runtime supervision

The process runs under a supervisor that maintains a **lease** and
**heartbeat** recorded in `RuntimeStates`. If heartbeats stop (hang, crash
loop), the lease expires and recovery workflows can take over rather than
leaving the venue with a silently dead system. See
[reliability and recovery](reliability-and-recovery.md).
