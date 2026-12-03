# Testing and Quality

## Approach

The project's highest-risk logic — money math, session lifecycle, and
idempotency — is covered by automated tests so that billing correctness is
verified, not assumed.

## Coverage areas

- **Session lifecycle** — start/adjust/end transitions, pricing modes
  (single vs. multiplayer), and edge cases like sessions spanning adjustments.
- **Invoicing math** — totals computed in integer EGP, invoice numbering under
  concurrency, immutability of settled invoices.
- **Idempotency** — duplicate-key replay returns the stored response; conflicting
  reuse of a key is rejected.
- **Business-day rules** — closing validation blocks unsettled sessions/invoices.
- **Power-outage compensation** — session-time adjustment correctness.

## Tooling

Tests run under the project's Node.js test tooling against an isolated test
database; the suite is deterministic and does not touch production data.

## Manual / operational verification

Because the system runs live in a real venue, changes are also validated
against real usage patterns: the station board, PWA install flow, Arabic
receipt output, and end-of-day cash reconciliation are exercised in situ.

## What is not claimed

No coverage percentage or certification is asserted here — the point of this
document is to show that correctness-critical paths are tested, not to
quantify coverage.
