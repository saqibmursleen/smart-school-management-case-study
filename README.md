# Smart School Management — Case Study

![Electron](https://img.shields.io/badge/Electron-2B2E3A?logo=electron&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?logo=sqlite&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Status](https://img.shields.io/badge/status-in%20production%20use-success)

A commercial, offline-first school administration desktop app, designed and
built end-to-end for Pakistani private schools. This repo is a **portfolio
write-up** — the product itself is closed-source and sold directly to
schools, so the code isn't here. What follows is the problem, the
architecture decisions, and the parts I'm proudest of getting right.

---

## The problem

Most school-management software assumes a always-on internet connection and
a server somewhere. That assumption doesn't hold for a lot of schools in
Pakistan: internet is unreliable, and a school administrator can't be asked
to babysit a cloud service. But they still need reliable financial records —
fees, salaries, expenses — that can't silently go wrong.

## What makes this different

- **Offline-first, not offline-tolerant.** The local SQLite database is the
  permanent source of truth at all times — not a cache that falls back when
  the network drops. The app is fully functional with zero internet, from
  first launch onward.
- **Optional multi-device sync.** When a school wants a second computer (e.g.
  front desk + accountant), a background sync engine keeps both in agreement
  via a dedicated Supabase project issued per school at activation — never
  required, always best-effort, never blocking.
- **Money never gets silently corrected.** Every fee, salary, and expense
  movement is an append-only ledger entry. Corrections are new, signed
  reversal rows referencing the original — never an `UPDATE` or `DELETE` on
  a financial record. This is what makes "why did this number change"
  always answerable, and what makes syncing money-relevant data safe: an
  in-place edit has no reliable way to travel between two databases that
  don't share a clock, but an immutable append does.
- **Tamper-verified paperwork.** Printed result cards and school-leaving
  certificates carry a permanent verification code, checkable at a public
  lookup screen — a real answer to "is this the certificate this school
  actually issued," not just "is the design hard to fake."
- **Genuinely bilingual.** Full Urdu with right-to-left layout, not a
  translated string table bolted onto an English-first UI.

## Tech stack

Electron + React + TypeScript, SQLite via Drizzle ORM, Tailwind + Radix UI,
Supabase (Postgres) for optional sync and licensing. No ORM abstraction
leaks past the service layer — the UI never touches the database directly,
which is what lets the business logic be tested headlessly (500+ checks
against an in-memory database, no GUI needed) rather than only by hand.

## What it does

Student & guardian records, households, fee vouchers and collection,
attendance, exams and result cards, a school store ledger, staff payroll,
general expenses with a profit/loss dashboard, ID cards, leaving
certificates, and role-based access control (admin / principal /
accountant / teacher) — each gated to exactly what that role should touch.

---

## Screenshots

| Dashboard | Fees |
|---|---|
| ![Dashboard](docs/screenshots/dashboard.png) | ![Fees](docs/screenshots/fees.png) |

| Students | Payroll |
|---|---|
| ![Students](docs/screenshots/students.png) | ![Payroll](docs/screenshots/payroll.png) |

---

## A few decisions I'd defend

- **No hard deletes on anything that syncs.** Every "remove" in the UI is a
  tombstone (`deletedAt`) or, for money, a reversal entry — because a real
  `DELETE` has nothing to transmit to a second installation that hasn't seen
  it yet. Getting this wrong is the kind of bug that only shows up months
  later as a support call about vanished records.
- **The secret key never ships.** Licensing and sync both talk to Supabase
  using only a publishable key, over a plain authenticated `fetch()` to a
  `SECURITY DEFINER` Postgres function — not the full Supabase SDK, which
  turned out to unconditionally open a WebSocket client that Electron's main
  process can't support. A secret key baked into a distributed desktop app
  is a secret key anyone who installs the app can extract.
- **Per-school data isolation.** Each activated school gets its own Supabase
  project and credentials at licensing time, not a shared multi-tenant
  database — one school's data is never a row-level-security policy away
  from another's.
- **Diverging chart for profit/loss.** The one dashboard metric that can go
  negative gets a proper zero-baseline diverging chart (bars grow up for
  profit, down for loss) instead of reusing the same always-positive bar
  style as the other trend charts — a small thing, but it's the difference
  between a chart that's honest about the data and one that isn't.

---

## Status

In active use. Built solo, end-to-end — architecture, backend services,
sync engine, UI, and the Urdu localization.

Interested in this for your school, or want to talk about the engineering
behind it? Reach out.
