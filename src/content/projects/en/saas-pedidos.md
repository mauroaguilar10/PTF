---
title: Comanda, real-time orders
summary: Ordering SaaS for takeaway and pizza shops. Customers order from a link, the kitchen sees it instantly, and the owner runs everything from a role-based dashboard.
status: en-desarrollo
order: 2
featured: true
stack: [TypeScript, Node.js, Fastify, React, PostgreSQL, Drizzle, Socket.IO, Zod]
repo: https://github.com/mauroaguilar10/Comanda
demo: https://comanda-dvk.pages.dev
started: 2026-11-27
---

## Problem

Small food shops in Villa Mercedes (San Luis, Argentina) take orders over WhatsApp and the phone. Messages get lost between chats, the kitchen finds out late, and customers don't know when their food is coming. Big delivery apps solve this, but they charge a high fee per order.

I wanted an in-house system that is easy to use from a phone and serves many shops at once.

## Solution

Comanda is a multi-tenant SaaS: a single deployment serves many shops with their data isolated.

- **Customers** open the shop from a link or QR code, fill a cart and order without an account. They get a link to track their order.
- **The kitchen** sees new orders instantly, with a sound alert, and moves them through received, preparing and ready.
- **Drivers** see orders ready for delivery and mark them on the way and delivered.
- **Owners and managers** edit the menu with photos, pause sold-out items, open and close the shop, and invite staff with a link to share over WhatsApp.

## Technical decisions

| Decision | Why | Discarded alternative |
| --- | --- | --- |
| Modular monolith in TypeScript | One deployment that is easy to run, with modules that never read each other's tables. An AI CRM can be added later without touching the rest. | Microservices: too much infrastructure for a one-person team. |
| Monorepo with shared Zod schemas | The API validates with the same schemas that type the web app. If a contract changes, the build fails before it reaches production. | Duplicated types in front and back end that drift silently. |
| PostgreSQL with `business_id` on every table | Per-shop data isolation in a single database, with transactions for critical paths such as order numbering. | One database per customer: more expensive and harder to migrate. |
| Custom auth with httpOnly cookies and Argon2 | The session is not exposed to JavaScript, and passwords are stored with today's recommended algorithm. | Tokens in `localStorage`, readable by any injected script. |
| Prices computed on the server | The shop only sends product and quantity. Trusting the browser's price would let anyone order a pizza for $1. | A total sent by the client. |
| Socket.IO with per-shop and per-order rooms | Each event reaches only those allowed to see it: the shop's dashboard or the customer holding the tracking link. | Polling the API every few seconds, slower and more expensive. |
| Amounts in cents | Integers: no floating-point rounding errors when adding up totals. | Decimal numbers. |

## Challenges

**Order numbers without duplicates.** At the counter people say "order 14", so each shop needs its own numbering. Two simultaneous orders could get the same number. I solved it with a sequence table and an `INSERT … ON CONFLICT DO UPDATE … RETURNING`, which is atomic in PostgreSQL.

**Orders that don't change with the menu.** If a shop raises a price or deletes a product, yesterday's order must still show what was charged. Each item stores a copy of the name and price at order time.

**Role permissions in the back end.** The kitchen can't cancel orders and drivers don't touch pickup orders. Valid transitions live in the shared package: the API enforces them and the web app uses them to show only the right buttons.

**Free deployment with secure sessions.** The web app and the API ended up on different domains, and the session cookie didn't travel between them. A Cloudflare function forwards `/api` to the API, so the browser sees a single origin and the cookie stays `SameSite`. WebSockets go through it too.

## Results

- **Live demo** on Cloudflare Pages, with the API on Render and PostgreSQL on Neon, for US$0 a month. Being a free plan, the API sleeps when idle and the first visit can take a minute.
- **173 automated tests** (API, web app and shared contracts). The API is tested without starting a server or a database.
- **CI on GitHub Actions**: every change goes through a pull request with typecheck, tests and build passing.
- Tested end to end in production: sign-up, menu, ordering from the shop and a real-time alert on the dashboard.

## Next steps

- Menu photos on Cloudflare R2.
- A custom domain and a dedicated server to use it with real shops.
- A CRM module with an AI agent that receives contacts, qualifies them and automates follow-up.
