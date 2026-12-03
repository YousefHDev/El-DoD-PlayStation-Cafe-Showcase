<div align="center">
  <img src="assets/project-logo.png" alt="El-DoD PlayStation Café logo" width="160">

  # El-DoD PlayStation Café

  A production management system for a real PlayStation café, built to run the day-to-day
  operations of a working venue: station sessions, orders, invoicing, cash tracking,
  end-of-day reporting, and offline resilience — all on a local network with optional
  restricted remote access.

  This repository is a **technical showcase** documenting the system's architecture,
  engineering decisions, and reliability mechanisms. It contains documentation and
  screenshots only — no application source code.
</div>

## Contents

- [The problem](#the-problem)
- [Key features](#key-features)
- [Screenshots](#screenshots)
- [Technology stack](#technology-stack)
- [Architecture](#architecture)
- [Database overview](#database-overview)
- [Engineering highlights](#engineering-highlights)
- [Reliability and recovery](#reliability-and-recovery)
- [Security and access control](#security-and-access-control)
- [Testing and quality](#testing-and-quality)
- [Deployment overview](#deployment-overview)
- [Limitations and scope](#limitations-and-scope)
- [Documentation](#documentation)
- [Author](#author)

## The problem

Running a PlayStation café means tracking time-based billing across many stations,
selling food and drinks, printing Arabic receipts, reconciling cash at the end of
every business day, and keeping the whole operation running even when the internet
or power goes out. Generic POS software does not model station sessions or survive
local outages; spreadsheets do not scale to a live multi-station floor.

El-DoD was built as a purpose-fit system for exactly this environment.

## Key features

- **Station management** — seven canonical PS5 stations with automatic numbering
  for any additional stations.
- **Session lifecycle** — start, pause/adjust, and end timed sessions with
  single-player and multiplayer pricing.
- **Products, orders, and invoices** — drink/food catalog, order management, and
  sequentially numbered invoices with Arabic receipts.
- **Cash payment tracking** — cash-only payment recording per order/invoice.
- **Business-day management** — explicit opening and closing of the business day
  with closing validation.
- **Revenue and operational reports** — per-day revenue, session, and station
  reporting.
- **Power outage handling** — recorded outages with automatic session-time
  adjustment.
- **Runtime health and recovery** — heartbeat/lease monitoring with recovery
  controls.
- **Real-time updates** — Socket.IO pushes keep station boards and dashboards live.
- **Progressive Web App** — installable, fast-loading client usable on LAN devices.
- **LAN-first deployment** — full read/write operation on the local network;
  authorized remote access is read-only.

## Screenshots

| Stations overview | Invoicing |
|---|---|
| ![Stations overview](screenshots/stations-overview.jpg) | ![Invoices](screenshots/invoices.jpg) |
| Live station board with session status and pricing | Sequentially numbered invoices with totals |

| Operational reports | Mobile PWA |
|---|---|
| ![Reports](screenshots/reports.jpg) | ![Mobile PWA](screenshots/mobile-pwa.jpg) |
| Revenue and session reporting for the business day | Installable PWA on a phone over the LAN |

## Technology stack

| Layer | Technology |
|---|---|
| Runtime | Node.js |
| API | Express 5, REST |
| Database | MongoDB replica set with Mongoose 9 |
| Real-time | Socket.IO |
| Auth | JWT with scrypt password hashing |
| Client | Progressive Web App (vanilla JS, service worker) |
| Hashing/crypto | Node.js `crypto` (scrypt) |

## Architecture

The system is a single Node.js process serving a REST API, a Socket.IO real-time
channel, and the PWA static client, backed by MongoDB. It is designed to run
unattended on a LAN host with a service supervisor.

```mermaid
flowchart LR
    subgraph Clients
        A[Reception desktop PWA]
        B[Station tablets]
        C[Mobile PWA]
    end
    subgraph Server["Node.js application (LAN host)"]
        D[Express REST API]
        E[Socket.IO gateway]
        F[Service layer / business logic]
        G[Idempotency & outbox]
        H[Runtime health monitor]
    end
    subgraph Data["MongoDB replica set"]
        I[(Operational collections)]
        J[(Audit / outbox / state)]
    end
    A & B & C -->|HTTPS/HTTP LAN| D
    A & B & C <-->|WebSocket| E
    D --> F
    E --> F
    F --> I
    F --> G --> J
    H --> F
```

Full diagrams: [system architecture](architecture/system-architecture.mmd) ·
[request lifecycle](architecture/request-lifecycle.mmd) ·
[business workflow](architecture/business-workflow.mmd)

## Database overview

Fifteen collections model the domain: `User`, `Station`, `Session`, `Product`,
`Order`, `Invoice`, `Payment`, `PowerOutage`, `BusinessDay`, `AuditLog`,
`OutboxEvent`, `Settings`, `Counter`, `IdempotencyKey`, and `RuntimeStates`.

Details: [database design](docs/database-design.md)

## Engineering highlights

- **Idempotent API operations** — `IdempotencyKey` records make retried
  mutations (crucial on flaky LAN connections) safe.
- **Runtime lease & heartbeat** — the supervisor renews a lease; loss of heartbeat
  triggers recovery instead of silent corruption.
- **Power outage compensation** — `PowerOutage` records plus session-time
  adjustment keep billing fair when electricity drops mid-session.
- **Whole-EGP monetary policy** — money is stored in integer EGP with defined
  rounding for derived values, eliminating floating-point errors in totals.
- **Business-day integrity** — explicit open/close with validation prevents
  sessions leaking across days and keeps reports consistent.
- **Historical financial preservation** — settled invoices and payments are never
  mutated retroactively.
- **Outbox pattern** — `OutboxEvent` decouples side effects from the request path.

Details: [backend engineering](docs/backend-engineering.md) ·
[reliability and recovery](docs/reliability-and-recovery.md)

## Reliability and recovery

The system is built to run unattended: health heartbeats, lease-based supervision,
idempotent writes, an event outbox for recoverable side effects, and explicit
recovery workflows. See [reliability and recovery](docs/reliability-and-recovery.md).

## Security and access control

- JWT authentication with short-lived tokens and role-based authorization.
- scrypt password hashing (memory-hard, no plaintext or fast-hash passwords).
- LAN-first network model; LAN clients have full write access while remote
  access is restricted to authorized, read-only viewing.
- `AuditLog` records sensitive operations for accountability.

Details: [security and access control](docs/security-and-access-control.md)

## Testing and quality

Automated tests cover the service layer, session lifecycle, invoicing math, and
idempotency behavior; see [testing and quality](docs/testing-and-quality.md).

## Deployment overview

Runs as a Windows service on the café LAN host, serving the PWA over the local
network with restricted remote access. See [deployment overview](docs/deployment-overview.md).

## Limitations and scope

- Single-venue deployment; not a multi-tenant SaaS.
- Cash payments only — no card/online payment integration.
- LAN-first design; remote access is deliberately read-only, not internet-facing.
- No source code is published here — this is a documentation showcase.

## Documentation

| Document | Contents |
|---|---|
| [Project overview](docs/project-overview.md) | Goals, scope, and users |
| [System architecture](docs/system-architecture.md) | Components and request flow |
| [Database design](docs/database-design.md) | Collections, models, relationships |
| [Backend engineering](docs/backend-engineering.md) | API design and engineering decisions |
| [Reliability and recovery](docs/reliability-and-recovery.md) | Health, leases, outages, recovery |
| [Security and access control](docs/security-and-access-control.md) | AuthN/AuthZ and audit |
| [Testing and quality](docs/testing-and-quality.md) | Test strategy and tooling |
| [Deployment overview](docs/deployment-overview.md) | Runtime and operations |

## Author

**Yousef Hesham** — Backend-focused Full Stack JavaScript developer, Cairo, Egypt.

- Portfolio: [github.com/YousefHDev](https://github.com/YousefHDev)
- LinkedIn: [linkedin.com/in/yousef-hesham-416863319](https://www.linkedin.com/in/yousef-hesham-416863319)

---

*Screenshots show real production data from the café's live system, published with
operator approval.*
