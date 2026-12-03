# Security and Access Control

## Authentication

- Staff authenticate with username/password; passwords are hashed with
  **scrypt** — a memory-hard KDF chosen over fast hashes (bcrypt/MD5-family)
  specifically to resist GPU cracking of a small user table.
- Sessions are carried via **JWT** tokens with limited lifetimes; the API
  validates signature and expiry on each request.

## Authorization

- **Role-based access control** — staff roles gate operations (e.g. owner-only
  recovery/health controls vs. reception operations).
- **LAN write / remote read-only** — the system is designed for the venue's
  local network, where staff have full write access. Remote access is
  deliberately restricted to authorized, **read-only** viewing, so an
  internet-facing path can never mutate venue data.

## Auditability

- `AuditLog` is an append-only record of sensitive operations, providing
  accountability for financial and administrative actions.

## Data minimization

- The domain requires no customer PII — customers are anonymous cash payers.
- No card data is stored or transmitted (cash-only).
- Connection strings and secrets live in environment configuration, never in
  code or this repository.

## Honest limitations

This is a single-venue LAN system, not an internet-facing service. It does not
claim enterprise compliance certifications. Its security posture is appropriate
to its deployment model: authenticated staff, hashed credentials, role checks,
audit logging, and minimal data exposure.
