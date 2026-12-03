# System Architecture

## Overview

El-DoD is a monolithic Node.js application deployed on a single machine on the
café LAN. One process hosts:

- the **Express 5 REST API** for all business operations,
- a **Socket.IO gateway** for real-time state propagation,
- the **static PWA client** (HTML/JS/service worker) served to browsers and
  installable devices,
- the **runtime health supervisor** that manages lease, heartbeat, and recovery.

MongoDB (replica set) runs alongside it as the single source of truth; the
replica set provides data redundancy on the venue host.

## Components

| Component | Responsibility |
|---|---|
| Express API | HTTP endpoints for stations, sessions, products, orders, invoices, payments, reports, business-day, settings |
| Socket.IO gateway | Pushes domain events to connected clients so boards update without polling |
| Service layer | Business logic: pricing, session lifecycle, invoicing, day closing, outage compensation |
| Idempotency layer | `IdempotencyKey` records deduplicate retried mutations |
| Outbox | `OutboxEvent` decouples side effects (e.g. receipt numbering, notifications) from requests |
| Health monitor | Lease + heartbeat supervision; detects stalls and drives recovery |
| PWA client | Installable frontend; works over LAN, caches assets via service worker |

## Data flow

1. A client (reception desktop, tablet, or phone) issues a REST call or a
   Socket.IO action over the LAN.
2. Auth middleware validates the JWT and role.
3. The service layer executes the business operation, writing state changes
   and related records so consistency is preserved where it matters.
4. Mutations that must be safe to retry are recorded with an
   `IdempotencyKey`; side effects are written to `OutboxEvent` and processed
   asynchronously.
5. Committed changes emit domain events through Socket.IO so every connected
   client re-renders the affected view.
6. `AuditLog` entries capture sensitive operations.

## Deployment shape

```mermaid
flowchart TB
    subgraph LAN["Café LAN"]
        subgraph Clients
            R[Reception desktop]
            T[Station tablets]
            M[Staff phones / PWA]
        end
        subgraph Host["Application host (Windows service)"]
            API[Express 5 API]
            RT[Socket.IO]
            PWA[PWA static + service worker]
            MON[Runtime health monitor]
            PROC[Outbox processor]
        end
        DB[("MongoDB replica set")]
    end
    Clients -->|REST + WS| API
    API --> DB
    API --> RT --> Clients
    PROC --> DB
    MON -->|lease/heartbeat| API
    PROC --> RT
    Clients -->|installable app| PWA
```

## Why a monolith here

For a single venue on one LAN, a modular monolith minimizes operational
surface: one process to supervise, one deployment, one backup target, no
network hop between services during an internet/power incident. Module
boundaries inside the codebase (services, middleware, models) keep the code
organized without distributed-systems overhead the venue does not need.
