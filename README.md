# Airbnb Clone — educational full-stack project

A clone of the Airbnb stays experience built with Next.js, FastAPI and SQLite. Guests can search, filter, pick dates, book with a **simulated** payment and manage trips. Hosts can create, edit and delete listings and see reservations.

> **Not affiliated with Airbnb, Inc.** A coursework project. Listings, hosts, reviews and bookings are fictional, nothing is charged, and photos are from [Unsplash](https://unsplash.com).

**Live demo:** https://airbnb-experience-psi.vercel.app · **API docs:** https://stays-demo-api.vercel.app/docs

## Tech stack

| Layer | Tech |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Leaflet |
| Backend | Python, FastAPI, SQLAlchemy 2, Pydantic 2 |
| Database | SQLite |
| Tests | pytest, Playwright smoke script |

## Run locally

Needs Python 3.11+ and Node 20+. Use two terminals.

**Terminal 1: backend** (http://localhost:8000, API docs at `/docs`)

```bash
cd backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python seed.py                  # creates and fills the database (--reset wipes it first)
uvicorn app.main:app --reload --port 8000
```

**Terminal 2: frontend** (http://localhost:3000)

```bash
cd frontend
npm install
cp .env.example .env.local      # NEXT_PUBLIC_API_URL=http://localhost:8000
npm run dev
```

## Tests

```bash
cd backend && source .venv/bin/activate && pytest -q
cd frontend && npm run lint && npm run build
```

Browser smoke test (both servers running, freshly seeded database, run from the repo root):

```bash
npm i --no-save playwright-core
node e2e/e2e.mjs
```

## Project structure

```
backend/    app/ (main, models, schemas, routers), seed.py, tests/
frontend/   app/ (routes), components/, lib/, types/
e2e/        browser smoke test
```

## Demo accounts

Switch from the account menu. This is **not real authentication**.

| Account | Role |
|---|---|
| Maya Chen | Guest |
| Lucas Moreau | Host |
| Priya Nair | Host |

## Deployment (Vercel)

Two Vercel projects from this repository:

| Project | Root directory | Environment variable |
|---|---|---|
| Frontend | `frontend` | `NEXT_PUBLIC_API_URL` = backend URL, no trailing slash |
| Backend | `backend` | `CORS_ORIGINS` = frontend URL, no trailing slash |

Redeploy after changing either variable.

## Limitations

- On Vercel the database is temporary: bookings, favorites and host edits can disappear.
- Payments are simulated and there are no real user accounts.
