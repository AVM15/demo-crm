# CRM — multi-tenant, ready to customize

A production-grade CRM base that is adapted to each client instead of built from scratch. The screenshots below use an invented insurance agency ("Seguros Ejemplo") with fictional data.

![Sales pipeline (Kanban)](docs/01-pipeline.png)

## What it solves
Small sales teams lose deals in spreadsheets and chat threads. This CRM gives every salesperson one board: who the lead is, what stage it is in, what is due next, and what the team is worth this month.

## Features
- Contacts, companies and deals
- **Kanban pipeline** with stages configurable per client (drag a card, or use the keyboard-friendly "move to" selector)
- Tasks and reminders with owner and due date; overdue items highlighted
- **Custom fields** per client (text, number, date, yes/no, choice), validated on the server
- Notes on every deal; full activity history
- **CSV import/export** with per-row error reporting (all-or-nothing import)
- Reports: value by stage, pipeline by owner, won/lost and close rate
- Demo data set for the insurance industry; adaptable to any sector
- English / Spanish interface, usable on a phone

## Screenshots
| | |
|---|---|
| ![Deal detail](docs/02-deal-detail.png) | ![Reports](docs/04-reports.png) |
| ![Contacts](docs/03-contacts.png) | ![Activities and tasks](docs/05-activities.png) |

On a phone:

<img src="docs/06-mobile-pipeline.png" width="240" alt="Mobile pipeline"> <img src="docs/07-mobile-reports.png" width="240" alt="Mobile reports">

## Built-in quality
- Login with password + **2FA (TOTP)** for admins
- **Data isolation per client** enforced in the database (PostgreSQL Row Level Security), with tests for every entity
- Immutable audit log of every business change
- Spreadsheet formula-injection protection on CSV export
- Automated tests, linting, type checks and security scan in CI
- Docker Compose deployment with automatic HTTPS

## Stack
Python · FastAPI · SQLAlchemy · PostgreSQL · Next.js · TypeScript · Tailwind · Docker

> The source code is private; a live demo is available on request. Demo video: coming soon.

🇲🇽 *CRM multi-cliente listo para personalizar. Código privado; pide una demo en vivo.*
