# Project Overview

## What it is

El-DoD is a management system built for a real, operating PlayStation café. It
replaces the mix of paper logs, spreadsheets, and memory that typically runs a
venue like this with a single system covering the full business day: opening,
station sessions, product sales, invoicing, cash reconciliation, reporting,
and closing.

It is a **single-venue, LAN-first application** — not a SaaS product. Every
design decision optimizes for one café floor, intermittent power/internet,
and non-technical staff.

## The real-world problem

A PlayStation café's core loop is time-based: customers rent stations by the
hour, buy drinks and food, and the owner must know, at any moment, which
stations are occupied, what each owes, and how much cash is in the drawer.

The specific pressures that shaped the system:

- **Time-based billing** — sessions must start, pause for outages, and end
  accurately; disputes over minutes cost real money.
- **Cash reconciliation** — end-of-day totals must be provable, not estimated.
- **Arabic receipts** — customers expect printed invoices in Arabic.
- **Unreliable infrastructure** — power cuts and internet dropouts are routine
  events, not exceptions; the system must compensate rather than corrupt.
- **Non-technical operators** — reception staff need a fast, forgiving UI.
- **Live visibility** — the floor board must reflect reality in real time.

## Users

- **Reception staff** — open/close the business day, manage sessions, products,
  orders, invoices, and payments.
- **Café owner/manager** — reports, audit trail, recovery and health controls.
- **Customers (indirectly)** — Arabic receipts, PWA on their phones.

## Scope

**In scope:** station/session management, product catalog, orders, invoices,
cash payments, business-day lifecycle, reports, power-outage compensation,
real-time updates, PWA client, LAN deployment with restricted remote access.

**Out of scope:** online/card payments, multi-venue tenancy, customer-facing
accounts, hardware integration (POS peripherals), public internet exposure.
