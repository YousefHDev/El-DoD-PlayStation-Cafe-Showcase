# Reliability and Recovery

The system is designed to run **unattended for entire business days** on café
hardware with a flaky power supply and intermittent internet. Reliability is
treated as a feature, not an afterthought.

## Runtime health: lease + heartbeat

- The application renews a heartbeat and holds a supervisor **lease** recorded
  in `RuntimeStates`.
- If heartbeats stop — hang, crash, or host problem — the lease expires,
  signaling that the runtime is unhealthy rather than silently wedged.
- Recovery controls can then restart or fail over the process cleanly.

## Idempotent operations

Every mutation a client might retry is idempotent (see
[backend engineering](backend-engineering.md#idempotency)). On a LAN where a
request can be sent twice after a blip, this is the difference between correct
billing and double charges.

## Power outage handling

- `PowerOutage` records capture outage windows.
- Session-time compensation is computed from the **overlap** between each
  outage window and the session's active interval — only the time a customer
  could not actually use the station is excluded, so partial overlaps are
  prorated correctly and billing stays fair.

## Business-day integrity

- `BusinessDay` documents enforce an explicit open → operations → close
  lifecycle.
- Closing validates that sessions are ended and invoices settled, so a day
  cannot be "closed" with money still in flight.
- Historical financial records are never retroactively mutated.

## Outbox recovery

`OutboxEvent` entries are durable. If the process dies after committing a
state change but before completing a side effect, the pending event is
replayed on restart — preventing lost receipts, notifications, or follow-up
actions.

## LAN-first resilience

Because the entire system runs on the local network, an internet outage does
not affect operations. Only the optional remote access depends on external
connectivity — and it is read-only, so even a remote-link failure cannot
interrupt venue operations.
