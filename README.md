# Go Sharm — Egypt Tourism Booking Platform

**An Arabic-first tourism booking platform for Egypt: hotels, tours, cities, and articles, with traveler accounts, company management, and a platform-admin dashboard — built phase by phase, each phase gated by its own acceptance criteria.**

I'm Wesam, an independent builder in Egypt. This repository is the public showcase for the project; the application code lives in a private repository.

![Go Sharm architecture overview](assets/architecture.png)

*Architecture overview diagram — not a screenshot.*

## What the platform does

- **Travelers** browse hotels, tours, cities, and articles (with city filtering), book hotels with a clear price summary, manage inquiries and bookings in their account, and save favorites
- **Companies** manage their presence and offers through dedicated company flows
- **Platform admins** see real statistics and the latest bookings in an admin dashboard, with role-gated access
- **Reviews** for traveler feedback
- **SEO** foundations for discoverability
- Role-based authentication (traveler / company / platform admin) via Clerk

## Architecture

A pnpm-workspace monorepo:

- **API** — Express 5
- **Web** — React 18 + Vite, Arabic-first interface
- **Data** — PostgreSQL 16 + Redis 7, Drizzle ORM with migrations and seeding
- **Auth** — Clerk, with webhook sync and on-first-request user provisioning
- **Local setup** — Docker Compose infrastructure, one-command database setup, GitHub Codespaces as the approved dev environment

## How it was built

Spec-first, in phases. A single source-of-truth specification governs field names, routes, and technology choices, and **no phase starts before the previous phase's acceptance criteria are confirmed**. Implemented so far, per the project's own records:

- Phases 0–6: setup, content, bookings, authentication, traveler account, reviews, company flows, SEO
- Production-readiness phase: CI and SAST, structured logging and audit trails, performance and caching, monitoring — with dedicated test suites for rate limiting, OpenAPI, backups/restore drills, and data retention

Every phase has its own acceptance test suite (API, UI, and live-user tests), and pending human checks are tracked explicitly rather than assumed done.

## Status

- ✅ Phases 0–6 and production-readiness work implemented, acceptance-gated
- 🔨 Pre-launch: not yet a public production service; content shown in development is seed/demo data
- ⚠️ No license selected; this showcase grants no reuse rights

## About me

Independent builder in Egypt, working on Arabic-first platforms and AI tools with a spec-first, validation-before-execution discipline.

- GitHub: [@weswes4](https://github.com/weswes4)
- X: [@weswes12](https://x.com/weswes12)

---

*Showcase repository only — no application code, credentials, or user data is published here. All rights reserved.*
