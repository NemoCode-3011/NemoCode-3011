
# Temilade Adeniyi

Full-Stack Developer · Nigeria

[Portfolio](https://adeniyitemilade-nine.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/temilade-adeniyi-vivian)

I design and build web applications end to end: the interface people use, the API behind it and the database underneath. I studied Sociology before I started writing code, and it still shapes how I work. I start with the people using a product and how they move through it, then design the data and the code around that.

I build with AI as a core part of my workflow. I use it to explore approaches, review code, learn new tools and move faster on the routine work, while the decisions stay mine: the architecture, the data model, what gets built and what gets cut. That's also where I'm heading: AI-powered developer tools that help people understand and improve the code they already have.

---

## Featured work

### REKÒ: a digital museum of Nigerian history

[Live site](https://reko-tan.vercel.app/) · [Frontend](https://github.com/NemoCode-3011/Rekonekt-Frontend) · [Backend](https://github.com/NemoCode-3011/Rekonekt-Backend)

Visitors explore exhibitions, stories, people, places, events and artifacts, and follow the connections between them. The team behind it manages everything through an admin area built into the app. The first exhibition covers the Benin Empire.

- **Connected content model:** a PostgreSQL schema that links people, places, events, artifacts and their sources, queried with plain SQL.
- **Accounts and security:** server sessions in HttpOnly cookies, email verification codes, Google sign-in, role-based admin access and Redis-backed rate limits.
- **Media:** uploads to Cloudflare R2, with files cleaned up when they're no longer used.
- **Narration:** exhibition sections read aloud with ElevenLabs. The audio is stored in R2 and reused until the text changes.
- **3D:** an annotated object viewer and a museum hall scene built with React Three Fiber.
- **Tests and CI:** Vitest and Testing Library on the frontend, Node's test runner on the backend, and GitHub Actions on both.

React 19 · TypeScript · Vite · Tailwind CSS · React Three Fiber · Node.js · Express 5 · PostgreSQL · Redis · Zod

### Go Big or Go Home: a gaming e-commerce store

[Live demo](https://gobigorgohome-eight.vercel.app) · [Repository](https://github.com/NemoCode-3011/go-big-or-go-home)

A store for games, consoles and gear, priced in naira, US dollars and pounds. Deployed as a portfolio demo, with payments in Paystack test mode.

- **Shopping:** catalogue with spec filters, full-text and fuzzy search, a server-checked cart synced across devices, wishlist and verified-buyer reviews.
- **Payments:** Paystack checkout with signed webhooks, 30-minute stock reservations and payment reconciliation.
- **AI setup builder:** shoppers describe what they want and Google Gemini fills in a compatible console or PC build.
- **Staff tools:** owner, manager and support roles, team invites, an audit log, order and product management, returns, refunds and review moderation.
- **Tests and CI:** 80+ tests, with GitHub Actions running migrations on a fresh database and the full test suite on every push.

React 19 · TypeScript · TanStack Query · Zustand · Express 5 · PostgreSQL · Redis · Gemini · Docker Compose

---

## What I work with

- **Frontend:** TypeScript, React, Vite, Tailwind CSS, React Three Fiber
- **Backend:** Node.js, Express, PostgreSQL, Redis, Zod
- **Tooling and hosting:** Docker Compose, Cloudflare R2, Vercel, GitHub Actions
- **AI in products:** Google Gemini API, ElevenLabs API

## What's next

I'm planning a set of AI-assisted developer tools, starting with Code Inspector, which will check a codebase for problems with code quality, security, dependencies, exposed secrets and maintainability. It's at the planning stage, not built yet.

