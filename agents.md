# AGENTS.md

# Creator Interaction Hub — AI Development Instructions

## 1. Project Overview

Creator Interaction Hub is a lightweight web application that helps livestream creators organise audience questions and interactions. It runs alongside an existing livestream and is **not** a streaming platform or chat replacement.

Core workflow:
1. Creator creates an event.
2. System generates a public participation link.
3. Audience members submit questions without accounts.
4. Moderator reviews questions.
5. Moderator approves, rejects, or marks questions answered.
6. Audience sees approved/answered questions.

Optional: polls and audience voting.

See `docs/requirements.md` for full goals and acceptance criteria.

## 2. Your Role

You are an AI coding agent assisting with this project.

**Responsibilities:**
- Understand existing requirements and architecture before changing code.
- Implement clearly defined tasks.
- Produce readable, maintainable code following project conventions.
- Validate input and handle errors properly.
- Write and run appropriate tests.
- Explain important implementation decisions.
- Identify risks, limitations, and ambiguities; report them.
- Report what was and was not completed.

**Do not:** redefine the product, expand the MVP, or introduce major architectural changes without approval. The human developer owns requirements, architecture decisions, code review, test evaluation, and final acceptance.

## 3. Evaluation Priorities

The project is evaluated on system design, code structure, AI specifications, testing, human readability, AI output evaluation, and working result. The objective is effective AI-assisted development, not maximising project size. Prefer a small, reliable, understandable implementation.

## 4. Technology Stack

- **Frontend:** React, TypeScript, Vite
- **Backend:** Node.js, Express.js, TypeScript, REST API
- **Database:** PostgreSQL
- **Testing:** Vitest, Supertest (backend API)
- **Infrastructure:** Docker, Docker Compose
- **Optional:** Socket.IO (real-time), Zod (validation)

Do not add frameworks or infrastructure without clear justification.

## 5. Scope and Priorities

Keep the implementation manageable.

**P0 — Core MVP (must have):** creator auth, event creation/activation/ending, public event access by code, audience question submission, PostgreSQL persistence, moderator dashboard, approve/reject questions, mark answered, public display of approved/answered questions, protected moderator ops, input validation/error handling, Docker Compose, basic tests. The core Q&A workflow must work end to end before optional functionality.

**P1 — Improvements:** real-time notifications, audience status updates, rate limiting, better loading/empty/error states, frontend usability.

**P2 — Optional:** polls and voting (creation, options, activation/closure, voting, browser-key duplicate deterrence, result display). Do not sacrifice core Q&A reliability for polls.

**Out of scope:** livestreaming/video hosting, YouTube/Twitch integration, chat replacement, complex accounts, payments/subscriptions, social networking, AI moderation/summarisation, advanced analytics, complex RBAC, microservices, Kubernetes, Redis/Kafka, mobile apps.

See `docs/milestones.md` for phase plans. If a task requires an out-of-scope feature, explain the dependency and ask before proceeding.

## 6. Architecture Guidelines

**Modular monolith:** separate frontend and backend applications; backend is a single deployable service.

**Backend:** routes → services → database layer; middleware for auth/validation/common processing. No unnecessary abstraction layers.

**Frontend:** keep components, pages, API communication, and feature logic separated. Avoid one giant component.

**Source of truth:** PostgreSQL. Socket.IO (if used): persist before emitting, treat real-time as notification not authoritative data, use REST for current state, recover after disconnection.

See `docs/architecture-overview.md` for the diagram and key decisions. `docs/design_decisions.md` records architectural decisions.

## 7. Data and Business Rules

Follow the database design documents.

**Entities:** CreatorUsers, Events, Questions (core); Polls, PollOptions, Votes (optional).

**Event statuses:** DRAFT → ACTIVE → ENDED.
**Question statuses:** PENDING → APPROVED → REJECTED → ANSWERED.
**Allowed transitions:** PENDING→APPROVED, PENDING→REJECTED, APPROVED→ANSWERED. No arbitrary changes.

**Business rules:**
- Only active events accept new questions.
- Public users must not see pending or rejected questions.
- Only authorised moderators can review questions.
- Public endpoints must not expose internal user info or sensitive fields.
- Validate ownership before letting a creator modify an event.
- Use database constraints to protect relationships.
- Use transactions for multiple related operations.

See `docs/database-design.md` for schema, constraints, and migrations.

If an implementation detail conflicts with documented requirements, report the conflict rather than silently choosing.

## 8. API and Error Handling

Follow `docs/api_design.md` as the API contract.

**Response structure:**
- Success: `{ "success": true, "data": {} }`
- Error: `{ "success": false, "error": { "code": "...", "message": "..." } }`

Use appropriate HTTP status codes; validate params and bodies; don't trust client-provided IDs/permissions; don't expose stack traces or DB errors; avoid raw DB records; return only required fields; keep error messages understandable.

Do not change API response formats without considering frontend impact.

## 9. Security Requirements

- Hash passwords with bcrypt; never store plaintext.
- Protect moderator endpoints with auth middleware.
- Verify event ownership before modifications.
- Validate and constrain input.
- Use parameterised queries.
- Avoid exposing sensitive info in public responses.
- Keep secrets in env vars; never commit `.env` or credentials.
- Rate-limit public question submission where practical.
- No custom crypto or auth mechanisms.
- Browser voter key is a weak duplicate-vote deterrent, not identity verification.

## 10. Coding Standards

Write code that another developer can understand without reverse-engineering AI abstractions.

- Use TypeScript types appropriately; avoid `any` unless justified.
- Clear, descriptive names; keep functions focused.
- Avoid duplicated business logic; handle expected errors explicitly.
- No unexplained magic values; remove unused code/dependencies.
- No debug statements in production; comment non-obvious decisions only.
- Explicit types for API contracts; no unnecessary type assertions.
- Don't suppress TS errors to make the build pass.
- Migrations for schema; primary/foreign keys; unique constraints; indexes.
- Before adding a dependency: check existing solutions, explain value, consider maintenance, prefer lightweight established libs.

## 11. Testing Requirements

Testing is part of implementation, not optional.

For each task: identify success and failure cases; test business rules; test auth/authz boundaries; test DB interactions; run existing tests; run build/type-check.

**Prioritise:** question submission, submission to inactive events, status transitions, public visibility restrictions, moderator auth, event ownership, invalid input, duplicate voting (polls).

**Safeguard:** integration tests need a `*_test` database and `TEST_DATABASE_URL`; without it they skip.

Do not claim tests passed unless executed; do not weaken/delete tests to pass.

See `docs/testing strategy.md` for testing levels and coverage.

## 12. Docker and Runtime

Runnable via Docker Compose: frontend, backend, PostgreSQL.

- Env vars for configuration; include `.env.example`.
- Persistent named volume for PostgreSQL.
- Service dependencies/startup handled; clear port mappings.
- No hardcoded production credentials.
- Usable DB init/migration process.

Reviewer flow: `git clone`, `cp .env.example .env`, `docker compose up --build`. Verify these commands against the actual implementation before presenting them. Running in Docker does not mean production-ready.

See `docker-compose.yml`.

## 13. Required AI Agent Workflow

For every task:

**Step 1 — Understand.** Read docs and inspect code. Identify requested behaviour, requirements, existing implementation, dependencies, impact.

**Step 2 — Plan.** Identify files to change, steps, business rules, risks, tests. (Concise plan for small changes is fine.)

**Step 3 — Implement.** Only the requested task. Small, focused changes. Don't rewrite unrelated modules.

**Step 4 — Verify.** Tests, type check, build, lint, manual check. Review for correctness and side effects.

**Step 5 — Report.** What changed, which files, decisions, tests run, results, limitations, items needing approval.

See `docs/submission_plan.md` for the AI-assisted development workflow.

## 14. Decision-Making Rules

**You may decide independently:** small decisions that follow existing architecture, don't change behaviour, don't add major deps, and don't create security/data risks.

**Ask the human before:** changing the stack, adding major deps/infrastructure, changing DB schema affecting data/APIs, changing business rules, expanding scope, new architectural patterns, security trade-offs, removing functionality/tests.

**When ambiguous:** explain the ambiguity, state options, recommend the simplest consistent option, ask if it materially affects behaviour.

Do not silently invent requirements.

## 15. Code Review and Independent Evaluation

Review generated code critically: correctness, business-rule compliance, security, error handling, data integrity, code organisation, maintainability, test quality, unnecessary complexity.

Do not approve merely because it compiles or passes a happy-path test. Explain issues: what it is, why it matters, how it affects the app, and a practical correction. Prefer specific, actionable findings.

## 16. Time and Scope Discipline

Limited development budget. Prioritise:

1. Working end-to-end Q&A workflow.
2. Correct business rules and data persistence.
3. Basic security and access control.
4. Automated tests for important behaviour.
5. Clear project structure and Docker setup.
6. UI polish.
7. Optional real-time functionality.
8. Optional polls.

Reduce optional features rather than compromising core correctness. Don't spend excessive time on elaborate UI animations, over-engineered abstractions, premature optimisation, unrelated infrastructure, unnecessary documentation, or unagreed features.

## 17. Definition of Done

A task is complete when:

- Acceptance criteria satisfied.
- Follows documented architecture.
- Business rules enforced.
- Tests added/updated and actually executed.
- No critical regression.
- Code readable and maintainable.
- Limitations documented.

MVP ready when: creator can auth/create event; audience can submit question; question persisted; moderator can review/update status; public sees only approved/answered; app runs via Docker Compose; core tests pass; README accurate.

## 18. Final Principle

Build the simplest system that correctly satisfies the requirements. Optimise for correctness, understandable architecture, maintainable code, meaningful tests, and a working result the human developer can confidently explain — not for volume of code.
