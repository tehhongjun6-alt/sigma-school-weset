# WESET — Sigma School Capstone

![WESET social fitness feed preview](frontend/docs/images/weset-feed-preview.png)

WESET is a full-stack fitness and social platform where users track workouts, discover exercises, look up food and nutrition, share fitness posts and connect with friends. It is my capstone project for the Sigma School Software Engineering Bootcamp.

**Train. Share. Together.**

## Live application

- App: [weset.vercel.app](https://weset.vercel.app)
- API: [gym-backed-production.up.railway.app](https://gym-backed-production.up.railway.app)

## Repository layout

| Folder | What it holds | Tech | Hosting |
|---|---|---|---|
| [`frontend/`](frontend) | React app: pages, auth flow, feed, workouts, exercises, food, friends | React 19, Vite, React Router, Supabase Auth and Storage, Vitest | Vercel |
| [`backend/`](backend) | Express REST API, database schema and external API integrations | Node.js, Express 5, PostgreSQL on Supabase, Jest, Supertest | Railway |

Each folder has its own README with setup steps, environment variables, routes and tests. Both keep the commit history of the repositories they came from (`gym-tracker-frontend` and `gym-backed`).

## Core features

- Email/password sign-up and Google OAuth through Supabase Auth
- Workout tracking with create, edit and delete, grouped by date and body part
- Social feed with text and image posts, public or friends-only
- User search, friend requests and friends list
- Exercise library (API Ninjas, free-exercise-db), food nutrition search (USDA FoodData Central) and meal ideas (TheMealDB)
- Every protected API route verifies the Supabase token and checks ownership, so users cannot read or change each other's data

## Running locally

```bash
# Back end (http://localhost:3000)
cd backend
npm install
npm run dev

# Front end (http://localhost:5173), in another terminal
cd frontend
npm install
npm run dev
```

Set up the database and `.env` files first, as described in [`backend/README.md`](backend/README.md) and [`frontend/README.md`](frontend/README.md).

## Tests

```bash
cd frontend && npm test -- --run   # Vitest + React Testing Library
cd backend && npm test             # Jest + Supertest, database and external APIs mocked
```

## More Sigma School work

The rest of my bootcamp exercises are collected in [sigma-school-bootcamp](https://github.com/tehhongjun6-alt/sigma-school-bootcamp).
