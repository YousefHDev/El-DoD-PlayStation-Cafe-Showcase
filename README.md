<div align="center">
  <img src="assets/project-logo.png" alt="El-DoD PlayStation Café logo" width="160">

<div align="center">

# 🎮 El-DoD PlayStation Café

**A production management system for a real PlayStation café — built to run the day-to-day operations of a working venue.**

Station sessions · Orders · Invoicing · Cash tracking · End-of-day reporting · Offline resilience

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express 5](https://img.shields.io/badge/Express%205-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socket.io&logoColor=white)](https://socket.io/)
[![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)](https://web.dev/progressive-web-apps/)

> ⚠️ **Technical Showcase Only** — This repository contains documentation and screenshots only. **No application source code is published here.**

</div>

---

## 📖 Overview

A production management system for a real PlayStation café, built to run the day-to-day operations of a working venue: station sessions, orders, invoicing, cash tracking, end-of-day reporting, and offline resilience — all on a local network with optional restricted remote access.

This repository is a **technical showcase** documenting the system's architecture, engineering decisions, and reliability mechanisms.

---

## 📑 Table of Contents

- [The Problem](#-the-problem)
- [Key Features](#-key-features)
- [Screenshots](#-screenshots)
- [Technology Stack](#-technology-stack)
- [Architecture](#-architecture)
- [Database Overview](#-database-overview)
- [Engineering Highlights](#-engineering-highlights)
- [Reliability & Recovery](#-reliability--recovery)
- [Security & Access Control](#-security--access-control)
- [Testing & Quality](#-testing--quality)
- [Deployment Overview](#-deployment-overview)
- [Limitations & Scope](#-limitations--scope)
- [Documentation](#-documentation)
- [Author](#-author)

---

## 🎯 The Problem

Running a PlayStation café means tracking time-based billing across many stations, selling food and drinks, printing Arabic receipts, reconciling cash at the end of every business day, and keeping the whole operation running even when the internet or power goes out.

Generic POS software does not model station sessions or survive local outages; spreadsheets do not scale to a live multi-station floor.

**El-DoD was built as a purpose-fit system for exactly this environment.**

---

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| 🕹️ **Station Management** | Seven canonical PS5 stations with automatic numbering for any additional stations. |
| ⏱️ **Session Lifecycle** | Start, pause/adjust, and end timed sessions with single-player and multiplayer pricing. |
| 🧾 **Products, Orders & Invoices** | Drink/food catalog, order management, and sequentially numbered invoices with Arabic receipts. |
| 💵 **Cash Payment Tracking** | Cash-only payment recording per order/invoice. |
| 📅 **Business-Day Management** | Explicit opening and closing of the business day with closing validation. |
| 📊 **Revenue & Operational Reports** | Per-day revenue, session, and station reporting. |
| ⚡ **Power Outage Handling** | Recorded outages with automatic session-time adjustment. |
| ❤️ **Runtime Health & Recovery** | Heartbeat/lease monitoring with recovery controls. |
| 🔄 **Real-Time Updates** | Socket.IO pushes keep station boards and dashboards live. |
| 📱 **Progressive Web App** | Installable, fast-loading client usable on LAN devices. |
| 🌐 **LAN-First Deployment** | Full read/write operation on the local network; authorized remote access is read-only. |

---

## 📸 Screenshots

### Stations Overview & Invoicing

| Stations Overview | Invoicing |
| :---: | :---: |
| ![Stations overview](screenshots/stations-overview.jpg) | ![Invoices](screenshots/invoices.jpg) |
| Live station board with session status and pricing | Sequentially numbered invoices with totals |

### Operational Reports & Mobile PWA

| Operational Reports | Mobile PWA |
| :---: | :---: |
| ![Reports](screenshots/reports.jpg) | ![Mobile PWA](screenshots/mobile-pwa.jpg) |
| Revenue and session reporting for the business day | Installable PWA on a phone over the LAN |

---

## 🛠 Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Runtime** | Node.js |
| **API** | Express 5, REST |
| **Database** | MongoDB replica set with Mongoose 9 |
| **Real-Time** | Socket.IO |
| **Auth** | JWT with scrypt password hashing |
| **Client** | Progressive Web App (vanilla JS, service worker) |
| **Hashing / Crypto** | Node.js `crypto` (scrypt) |

---

## 🏗 Architecture

The system is a single Node.js process serving a REST API, a Socket.IO real-time channel, and the PWA static client, backed by MongoDB. It is designed to run unattended on a LAN host with a service supervisor.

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

**Full diagrams:**

- [System Architecture](architecture/system-architecture.mmd)
- [Request Lifecycle](architecture/request-lifecycle.mmd)
- [Business Workflow](architecture/business-workflow.mmd)

---

## 🗄 Database Overview

Fifteen collections model the domain:

`User` · `Station` · `Session` · `Product` · `Order` · `Invoice` · `Payment` · `PowerOutage` · `BusinessDay` · `AuditLog` · `OutboxEvent` · `Settings` · `Counter` · `IdempotencyKey` · `RuntimeStates`

📄 **Details:** [Database Design](docs/database-design.md)

---

## ⚙️ Engineering Highlights

- 🔁 **Idempotent API Operations** — `IdempotencyKey` records make retried mutations (crucial on flaky LAN connections) safe.
- ❤️ **Runtime Lease & Heartbeat** — The supervisor renews a lease; loss of heartbeat triggers recovery instead of silent corruption.
- ⚡ **Power Outage Compensation** — `PowerOutage` records plus session-time adjustment keep billing fair when electricity drops mid-session.
- 💰 **Whole-EGP Monetary Policy** — Money is stored in integer EGP with defined rounding for derived values, eliminating floating-point errors in totals.
- 📅 **Business-Day Integrity** — Explicit open/close with validation prevents sessions leaking across days and keeps reports consistent.
- 🏦 **Historical Financial Preservation** — Settled invoices and payments are never mutated retroactively.
- 📤 **Outbox Pattern** — `OutboxEvent` decouples side effects from the request path.

📄 **Details:** [Backend Engineering](docs/backend-engineering.md) · [Reliability and Recovery](docs/reliability-and-recovery.md)

---

## 🛡 Reliability & Recovery

The system is built to run unattended: health heartbeats, lease-based supervision, idempotent writes, an event outbox for recoverable side effects, and explicit recovery workflows.

📄 **Details:** [Reliability and Recovery](docs/reliability-and-recovery.md)

---

## 🔐 Security & Access Control

- 🔑 JWT authentication with short-lived tokens and role-based authorization.
- 🔒 scrypt password hashing (memory-hard, no plaintext or fast-hash passwords).
- 🌐 LAN-first network model; LAN clients have full write access while remote access is restricted to authorized, read-only viewing.
- 📝 `AuditLog` records sensitive operations for accountability.

📄 **Details:** [Security and Access Control](docs/security-and-access-control.md)

---

## 🧪 Testing & Quality

Automated tests cover the service layer, session lifecycle, invoicing math, and idempotency behavior.

📄 **Details:** [Testing and Quality](docs/testing-and-quality.md)

---

## 🚀 Deployment Overview

Runs as a **Windows service** on the café LAN host, serving the PWA over the local network with restricted remote access.

📄 **Details:** [Deployment Overview](docs/deployment-overview.md)

---

## ⚠️ Limitations & Scope

- 🏢 Single-venue deployment; **not** a multi-tenant SaaS.
- 💵 Cash payments only — no card/online payment integration.
- 🌐 LAN-first design; remote access is deliberately read-only, not internet-facing.
- 📄 No source code is published here — this is a documentation showcase.

---

## 📚 Documentation

| Document | Contents |
| :--- | :--- |
| [Project Overview](docs/project-overview.md) | Goals, scope, and users |
| [System Architecture](docs/system-architecture.md) | Components and request flow |
| [Database Design](docs/database-design.md) | Collections, models, relationships |
| [Backend Engineering](docs/backend-engineering.md) | API design and engineering decisions |
| [Reliability and Recovery](docs/reliability-and-recovery.md) | Health, leases, outages, recovery |
| [Security and Access Control](docs/security-and-access-control.md) | AuthN/AuthZ and audit |
| [Testing and Quality](docs/testing-and-quality.md) | Test strategy and tooling |
| [Deployment Overview](docs/deployment-overview.md) | Runtime and operations |

---

## 👤 Author

**Yousef Hesham** — Backend-focused Full Stack JavaScript Developer, Cairo, Egypt.

[![GitHub](https://img.shields.io/badge/GitHub-YousefHDev-181717?style=for-the-badge&logo=github)](https://github.com/YousefHDev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Yousef%20Hesham-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/yousef-hesham-416863319)
[![Portfolio](https://img.shields.io/badge/Portfolio-Live-000000?style=for-the-badge&logo=vercel)](https://yousefheshamportfolio.vercel.app)

---

<div align="center">

© Yousef Hesham. All rights reserved.

</div>
