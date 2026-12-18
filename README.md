# Creator Interaction Hub
[![CI](https://github.com/AngusTso/Creator-Interaction-Hub/actions/workflows/ci.yml/badge.svg)](https://github.com/AngusTso/Creator-Interaction-Hub/actions/workflows/ci.yml)

Docker-runnable audience Q&A companion for livestream creators, with moderation, polls, and live updates. Not a streaming platform or a chat replacement.

## Screenshots

| Creator dashboard | Moderation queue |
|---|---|
| ![Creator dashboard](docs/screenshots/creator-dashboard.png) | ![Moderation queue](docs/screenshots/moderation-queue.png) |

| Public audience page | Poll results |
|---|---|
| ![Public audience page](docs/screenshots/audience-view-question-and-polls.png) | ![Poll results](docs/screenshots/poll-and-pollcreation.png) |

## Features

- **Creator registration and login** — self-service accounts with JWT access tokens.
- **Event management** — create events and move them through `DRAFT → ACTIVE → ENDED`.
- **Audience question submission** — viewers submit questions without creating an account; only active events accept new questions.
- **Moderation** — approve, reject, or mark questions as answered from a protected moderator queue.
- **Public approved-question display** — audiences see only approved or answered questions for a public event code.
- **Real-time notifications** — Socket.IO pushes new-question alerts to moderators and update events to public pages.
- **Polls with duplicate-vote discouragement** — create polls with 2–6 options, one active poll per event, browser-issued voter key to discourage repeat votes in the same browser.

## Quick start

### Prerequisites

- Docker Engine or Docker Desktop with Docker Compose
- Node.js 22 or newer and npm, for running checks outside Docker
- PostgreSQL 17, if running the backend or integration tests outside Docker

### Environment configuration

| Variable | Purpose | Default in example |
| --- | --- | --- |
| `POSTGRES_DB` | PostgreSQL database name | `creator_hub` |
| `POSTGRES_USER` | PostgreSQL user | `creator_hub` |
| `POSTGRES_PASSWORD` | Local PostgreSQL password | Replace before starting |
| `API_PORT` | Host port for the backend | `3000` |
| `API_BIND_ADDRESS` | Host address for the backend API port | `127.0.0.1` |
| `FRONTEND_PORT` | Host port for the frontend | `5173` |
| `POSTGRES_PORT` | Host port for the Compose PostgreSQL service | `5432` |
| `JWT_SECRET` | Secret used to sign access tokens | Replace before starting |
| `SEED_CREATOR_USERNAME` | Local demo creator username | `demo_creator` |
| `SEED_CREATOR_PASSWORD` | Local demo creator password | Replace before starting |
| `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD` | Local PostgreSQL connection; Compose overrides these | See `.env.example` |


Use a unique random JWT secret of at least 32 characters. The sample creator is for local evaluation only; do not reuse these credentials outside development. `PG*` variables configure a locally installed PostgreSQL server; Compose overrides them to connect to its `db` service.

## Start the application

From the repository root, copy the example file and start all services:

```sh
cp .env.example .env
docker compose up --build
```

On Windows PowerShell, use `Copy-Item .env.example .env` for the first command.
Open <http://localhost:5173> for the frontend or
<http://localhost:3000/api/health> for the backend health endpoint. The health
endpoint also checks its PostgreSQL connection.

Docker Compose waits for PostgreSQL and the backend health checks before
starting dependent services. PostgreSQL data is stored in the `postgres_data`
named volume. The backend applies SQL migrations and creates the demo creator
on startup. The seed is idempotent and does not change an existing creator's
password.

The API is available at `http://localhost:3000/api`:

- `POST /auth/login`
- `POST /auth/register`
- `POST /events`, `GET /events`, `GET /events/:id`
- `PATCH /events/:id/status`
- `POST /events/:id/polls`, `GET /events/:id/polls`
- `PATCH /polls/:id/status`, `POST /polls/:id/votes`
- `GET /public/events/:publicCode`
- `POST /public/events/:publicCode/questions`
- `GET /public/events/:publicCode/questions`
- `GET /public/events/:publicCode/polls`
- `GET /events/:id/questions`
- `PATCH /questions/:id/status`

Creator endpoints require the bearer token returned by login. Event lifecycle
transitions are `DRAFT → ACTIVE → ENDED`; questions and poll voting are
accepted only while the event is active. A poll has 2–6 distinct options and
only one poll per event can be active. Results are public while the poll is
active and remain available after it closes. Ending an event closes its active
poll. Login tokens expire after 15 minutes and there is no refresh-token
endpoint.

In-memory per-IP limits apply to registration/login (10 per 15 minutes),
question submissions (5 per 10 minutes), and poll votes (20 per 10 minutes).
Counters reset when the backend restarts. The backend API host port is bound
to loopback; browser calls go through Vite, which forwards the client address
to the backend for local rate limiting. This setup is for the single-instance
local Docker app, not production-scale abuse protection.

The seeded demo creator remains available alongside self-registration. There
is no email verification or account recovery flow.

## Run checks

Install dependencies and run backend tests and the type check:

```sh
npm ci --prefix backend
npm test --prefix backend
npm run typecheck --prefix backend
```

API integration tests use a dedicated PostgreSQL database whose name ends in
`_test`. Create that database separately and set `TEST_DATABASE_URL` in the
ignored `.env` file (see the commented example in `.env.example`). The test
setup refuses to clear tables unless this safeguard is satisfied. Without that
variable, database integration tests are skipped.

Install frontend dependencies and verify its TypeScript and production build:

```sh
npm ci --prefix frontend
npm test --prefix frontend
npm run typecheck --prefix frontend
npm run build --prefix frontend
```

Frontend tests use Vitest and React Testing Library. Creator access tokens are
kept in memory and are cleared when the page reloads; after the 15-minute token expiry, sign in again.

## How it works / Architecture

Creator Interaction Hub is a modular monolith: a single deployable backend service with separate route, service, middleware, and database layers, plus a separate React frontend application. Data persists in PostgreSQL; real-time notifications use Socket.IO layered on top of the REST API.

- [Architecture overview](./docs/architecture-overview.md) — diagram and key decisions.
- [AI-assisted workflow](./docs/ai-workflow.md) — development roles, review process, and time estimate.

The stack is React + TypeScript (Vite) for the frontend and Node.js + Express + TypeScript for the backend, with PostgreSQL as the database and Socket.IO for real-time updates.

## API summary

**Authentication**
- `POST /auth/register` — create a creator account.
- `POST /auth/login` — receive a JWT bearer token (15-minute expiry, no refresh endpoint).

**Events (creator, bearer token required)**
- `POST /events` — create an event (starts in `DRAFT`).
- `GET /events` — list the creator's events.
- `GET /events/:id` — get one event.
- `PATCH /events/:id/status` — transition `DRAFT → ACTIVE → ENDED`.

**Questions (creator moderation, bearer token required)**
- `GET /events/:id/questions` — list questions for moderation.
- `PATCH /questions/:id/status` — set `PENDING → APPROVED`, `PENDING → REJECTED`, or `APPROVED → ANSWERED`.

**Public questions (no auth)**
- `GET /public/events/:publicCode` — public event details.
- `POST /public/events/:publicCode/questions` — submit a question (active events only).
- `GET /public/events/:publicCode/questions` — list approved/answered questions.

**Polls (creator, bearer token required)**
- `POST /events/:id/polls` — create a poll with 2–6 options.
- `GET /events/:id/polls` — list polls for an event.
- `PATCH /polls/:id/status` — activate or close a poll (one active poll per event).
- `POST /polls/:id/votes` — cast a vote (browser-issued voter key discourages duplicates).

**Public polls (no auth)**
- `GET /public/events/:publicCode/polls` — list polls and results for a public event.

Allowed question status transitions: `PENDING → APPROVED`, `PENDING → REJECTED`, `APPROVED → ANSWERED`. No arbitrary status changes are permitted.

## Limitations

- Poll duplicate-vote prevention is localStorage-based and browser-specific; clearing storage or switching devices bypasses it. It is a deterrent, not reliable identity verification.
- Rate limiting is in-memory and per backend instance; counters reset when the backend restarts.
- Access tokens are held in memory with a 15-minute expiry and there is no refresh-token endpoint.
- There is no email verification or account recovery flow.

## License

[MIT License](./LICENSE)
