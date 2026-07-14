# MoGo

MoGo is an Arabic-first food delivery MVP for El Mahalla El Kubra, Egypt. The first release focuses on one practical ordering loop: customer authentication and address readiness, approved restaurants, restaurant-managed menus and orders, admin oversight, cash on delivery, and manual delivery coordination.

## Current Status

This repository currently contains product foundation documents, Feature Spec 001, and the initial project folder structure. It does not yet contain implemented Flutter, Next.js, or Supabase application code.

## Repository Structure

```text
apps/
  customer_app/        Flutter customer app, to be scaffolded later
  admin_dashboard/     Next.js admin dashboard, to be scaffolded later
  restaurant_portal/   Next.js restaurant portal, to be scaffolded later

supabase/
  migrations/          Supabase SQL migrations, empty until schema implementation begins
  functions/           Supabase Edge Functions, empty until server logic is needed
  seed/                Seed data files, empty until approved seed data is defined

docs/
  product-foundation/  MoGo product foundation documents
  adr/                 Architecture decision records
  api/                 API and interface documentation
  setup/               Local development and Supabase setup docs

specs/
  001-auth-location-address-onboarding/
                        First feature specification

tasks/
  plan.md              MVP implementation plan
  todo.md              MVP task list
```

## Core Architecture

- Customer app: Flutter.
- Admin dashboard: Next.js.
- Restaurant portal: Next.js responsive web app.
- Backend: Supabase Auth, PostgreSQL, Row Level Security, Storage, Realtime, and Edge Functions only when needed.
- Notifications: Firebase Cloud Messaging when push notifications are introduced.
- Initial city: El Mahalla El Kubra.
- Initial payment method: cash on delivery.

## Setup Docs

- [Local development](docs/setup/local-development.md)
- [Supabase setup](docs/setup/supabase-setup.md)
- [Architecture decisions](docs/adr/001-architecture-decisions.md)

## Environment

Copy `.env.example` to `.env.local` for local development and fill in local or project-specific values. Never commit real secrets.

## Implementation Order

1. Review and approve Feature Spec 001.
2. Scaffold the Flutter customer app in `apps/customer_app/`.
3. Scaffold the Next.js admin dashboard in `apps/admin_dashboard/`.
4. Scaffold the Next.js restaurant portal in `apps/restaurant_portal/`.
5. Configure Supabase project settings and local environment.
6. Implement Feature Spec 001 incrementally: schema design, RLS design, migrations, Flutter auth routing, address onboarding, address CRUD, route guards, tests, and manual QA.

## Git Workflow

- Use short-lived branches from `main`.
- Keep each change small and focused.
- Use `docs:` commits for documentation-only changes.
- Do not commit `.env`, `.env.local`, build output, `.next/`, `node_modules/`, or generated app build folders.
- Before implementation work, verify the relevant feature spec and task list are approved.

