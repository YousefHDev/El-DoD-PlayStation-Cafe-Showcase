# Database Design

MongoDB (deployed as a replica set) with Mongoose 9. Fifteen collections model
the venue's domain. All monetary values are stored as **integer EGP** — see
[backend engineering](backend-engineering.md#money-policy).

> **Note:** this document is a high-level conceptual overview of the data
> model. Field-level schemas, indexes, and constraints are intentionally not
> reproduced here.

## Collections

| Collection | Responsibility |
|---|---|
| `User` | Staff accounts: credentials (scrypt hash), role, status |
| `Station` | PlayStation stations: canonical numbering, type, status |
| `Session` | Timed station usage: start/end, pricing mode, player count, adjustments |
| `Product` | Sellable items (drinks/food): name, price, category, availability |
| `Order` | Groups product lines for a session or walk-in sale |
| `Invoice` | Numbered bill: lines, totals, status, Arabic receipt data |
| `Payment` | Cash payment records linked to invoices/orders |
| `PowerOutage` | Recorded outage windows used for session-time compensation |
| `BusinessDay` | A business day's open/close state, opening/closing cash, validation |
| `AuditLog` | Append-only record of sensitive operations |
| `OutboxEvent` | Pending side effects for asynchronous, recoverable processing |
| `Settings` | Venue configuration: station prices, receipt text, feature flags |
| `Counter` | Atomic sequence counters (invoice numbers, etc.) |
| `IdempotencyKey` | Stored keys + response hashes for safe mutation retries |
| `RuntimeStates` | Health/lease/heartbeat state for supervised processes |

## Key relationships

```mermaid
erDiagram
    %% Conceptual relationships — field-level detail not shown
    User ||--o{ AuditLog : performs
    Station ||--o{ Session : hosts
    Session ||--o{ Order : contains
    Session ||--o{ Invoice : billed_as
    Order ||--|{ Product : includes
    Invoice ||--o{ Payment : settled_by
    BusinessDay ||--o{ Session : contains
    BusinessDay ||--o{ Invoice : contains
    PowerOutage ||--o{ Session : adjusts
    Counter ||--o{ Invoice : numbers
    IdempotencyKey }o--|| User : owned_by
    OutboxEvent }o--|| Session : about
```

## Design decisions

- **Canonical stations + auto-numbering** — seven named PS5 stations are
  seeded; any additional station gets the next number automatically, so the
  floor can grow without schema changes.
- **BusinessDay as a boundary** — sessions, invoices, and payments belong to a
  business day; closing validates that everything is settled, which keeps
  reports and cash reconciliation trustworthy.
- **Counter collection** — invoice numbering uses an atomic counter, not
  `count() + 1`, so concurrent invoice creation cannot produce duplicates.
- **Append-only financial records** — settled `Invoice`/`Payment` documents are
  never mutated; corrections go through new compensating records.
- **IdempotencyKey + OutboxEvent + RuntimeStates** exist specifically for
  reliability: safe retries, recoverable side effects, and crash detection.

## What is deliberately not stored

No customer PII is required by the domain — customers are anonymous cash
payers identified only on receipts. No card data exists because payments are
cash-only.
