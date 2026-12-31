# Temilade Adeniyi

Product-Minded Full-Stack Developer · Nigeria

[Portfolio](https://adeniyitemilade-nine.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/temilade-adeniyi-vivian)

I build web applications end to end with TypeScript, React, Node.js, PostgreSQL and Redis: the interface people use, the API behind it and the database underneath.

I studied Sociology before I started writing code, and it still shapes how I work:

- **Product decisions:** I start with who is using the product, what they're trying to do and where they get stuck.
- **Data modelling:** I map the people, roles and relationships first, then design the tables around them.
- **Scope:** I decide what the first version needs and what to cut, so what's left can be tested and shipped properly.

I use AI to explore approaches, review code and move faster on routine work. The architecture, the data model and the trade-offs stay my decisions.

---

## Featured work

### REKÒ: a digital museum of Nigerian history

[Live site](https://reko-tan.vercel.app/) · [Frontend](https://github.com/NemoCode-3011/Rekonekt-Frontend) · [Backend](https://github.com/NemoCode-3011/Rekonekt-Backend)

Visitors explore exhibitions, stories, people, places, events and artifacts, and follow the connections between them. The team behind it manages everything through an admin area built into the app. The first exhibition covers the Benin Empire.

**Problem:** history is hard to follow when its people, places and events are scattered across separate pages. **Outcome:** a live museum where visitors can move between linked subjects, and new content is published from an admin area without touching code.

- **Connected content model:** a PostgreSQL schema that links people, places, events, artifacts and their sources, queried with raw SQL.
- **Accounts and security:** server sessions in HttpOnly cookies, email verification codes, Google sign-in, role-based admin access and Redis-backed rate limits.
- **Media:** uploads to Cloudflare R2, with files cleaned up when they're no longer used.
- **Narration:** exhibition sections read aloud with ElevenLabs. The audio is stored in R2 and reused until the text changes.
- **3D:** an annotated object viewer and a museum hall scene built with React Three Fiber.
- **Tests and CI:** Vitest and Testing Library on the frontend, Node's test runner on the backend, and GitHub Actions on both.

React 19 · TypeScript · Vite · Tailwind CSS · React Three Fiber · Node.js · Express 5 · PostgreSQL · Redis · Zod

### Go Big or Go Home: a gaming e-commerce store

[Live demo](https://gobigorgohome-eight.vercel.app) · [Repository](https://github.com/NemoCode-3011/go-big-or-go-home)

A store for games, consoles and gear, priced in naira, US dollars and pounds. Deployed as a portfolio demo, with payments in Paystack test mode.

**Problem:** online stores lose money and trust when they oversell stock, mishandle payments or let shoppers buy parts that don't fit together. **Outcome:** a working store, from search to refund, that holds stock during checkout, verifies every payment and checks each setup for compatibility.

- **Shopping:** catalogue with spec filters, full-text and fuzzy search, a server-checked cart synced across devices, wishlist and verified-buyer reviews.
- **Payments:** Paystack checkout with signed webhooks, 30-minute stock reservations and reconciliation for payments left pending.
- **AI setup builder:** shoppers describe what they want and Google Gemini suggests a console or PC build. The server then checks every pick against stock and compatibility rules.
- **Staff tools:** role-based access (RBAC) for owners, managers and support, team invites, an audit log, order and product management, returns, refunds and review moderation.
- **Tests and CI:** 80+ tests, with GitHub Actions running migrations on a fresh database and the full test suite on every push.

React 19 · TypeScript · TanStack Query · Zustand · Express 5 · PostgreSQL · Redis · Gemini · Docker Compose

---

## What I work with

- **Frontend:** TypeScript, React, Vite, Tailwind CSS, React Three Fiber
- **Backend:** Node.js, Express, PostgreSQL, Redis, Zod
- **Tooling and hosting:** Docker Compose, Cloudflare R2, Vercel
- **Testing and CI:** Vitest, Testing Library, Node's test runner, GitHub Actions
- **AI in products:** Google Gemini API, ElevenLabs API
