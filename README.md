# CRM — multi-tenant, ready to customize

A production-grade CRM base that is adapted to each client instead of built from scratch.

## Features
- Contacts, companies and deals
- **Kanban pipeline** with stages configurable per client
- Tasks and reminders with owner and due date; overdue items highlighted
- **Custom fields** per client (text, number, date, choice), validated
- **CSV import/export** with per-row error reporting
- Reports: value by stage, by owner, won/lost
- Demo data set for the insurance industry
- English / Spanish interface

## Built-in quality
- Login with password + **2FA (TOTP)** for admins
- **Data isolation per client** enforced in the database (PostgreSQL Row Level Security), with tests for every entity
- Immutable audit log of every business change
- Spreadsheet formula-injection protection on CSV export
- Automated tests, linting, type checks and security scan in CI
- Docker Compose deployment with automatic HTTPS

## Stack
Python · FastAPI · SQLAlchemy · PostgreSQL · Next.js · TypeScript · Tailwind · Docker

> Screenshots and demo video: coming soon. The source code is private; contact me for a live demo.

🇲🇽 *CRM multi-cliente listo para personalizar. Código privado; pide una demo en vivo.*
