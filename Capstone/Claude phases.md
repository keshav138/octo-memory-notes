I checked the repo. It currently has only `frontend/` (Vite + React + Tailwind + React Router) with Home, Login, Signup, About and Features pages. There is no `backend/` folder and no API contract yet. Login and signup already exist on the frontend, so auth is the natural first backend deliverable.

## 1. Setup before the agent writes any code

- **Same repo, new folder.** Create a `backend/` folder next to `frontend/` on a branch such as `backend/init`, and open PRs into `main`.
- **Pick one vector store.** The proposal's diagram says "pgvector / Pinecone" but the stack table says pgvector. Use pgvector only. It's one less service, and it's already in Postgres.
- **Write a context file at the repo root.** Name it `AGENTS.md`, or `CLAUDE.md` if you use Claude Code. Put these in it:
    - Stack: FastAPI, SQLAlchemy 2.0 async, Alembic, PostgreSQL + pgvector, Redis, Celery, Playwright, sentence-transformers, spaCy.
    - Conventions: `/api/v1` prefix, layered structure (`routers/ services/ models/ schemas/`), Pydantic v2, type hints everywhere.
    - Commands: how to run, test and lint (ruff, pytest).
    - Rules: no new dependencies without asking, one phase per session, tests required.
- **Add `docs/PROPOSAL.md`.** Convert the PDF into markdown so the agent can reference it.

## 2. Build in phases (one phase = one agent session = one PR)

| Phase                          | Scope                                                                                                                                                  | Done when                                                 |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------- |
| **P0 Scaffold**                | App factory, pydantic-settings, `docker-compose` (Postgres+pgvector, Redis), async DB, Alembic, CORS for the Vite dev origin, `/health`, pytest + ruff | `docker compose up` works and `/docs` loads               |
| **P1 Auth & users**            | Roles (student / faculty / recruiter / admin), institution (tenant) model, signup, login, refresh, `/me`, password hashing, JWT                        | The existing `/login` and `/signup` pages work against it |
| **P2 Profiles & skills**       | Skill taxonomy, student/faculty/recruiter profiles, resume upload, spaCy NER parsing                                                                   | Upload a resume and get extracted skills back             |
| **P3 Matching & gap analysis** | Job model, embeddings stored in a pgvector column, cosine-similarity match endpoint, gap analysis (match % plus missing skills)                        | `GET /matches` returns ranked jobs with a gap list        |
| **P4 ETL**                     | Celery + beat, Playwright scraper for one or two job sources, then normalize, embed and upsert                                                         | A scheduled task populates jobs                           |
| **P5 Academician loop**        | CRUD for sabbaticals, consultancy RFPs and FDPs, plus applications                                                                                     | Faculty can apply to an RFP                               |
| **P6 Recommendations**         | Course catalog and gap-to-course suggestions (affiliate tracking can be a stub)                                                                        | Gaps return course suggestions                            |

Monetization (licensing tiers, fees) can be documented but not built for a capstone demo.

## 3. How to drive the agent

1. **Plan first, then code.** Ask it for a plan (file list, models, endpoints) and approve it before it writes anything.
2. **One phase per session.** Give it explicit acceptance criteria and have it write the tests as it goes.
3. **Review every diff.** Check auth, migrations and anything touching the DB yourself. Agents tend to over-build and add unrequested dependencies.
4. **Commit after each green test run**, so you can roll back cleanly.
5. **Update `AGENTS.md` at the end of each phase** with decisions made and any gotchas, so the next session starts with the right context.
6. **Agree the contract with the frontend team early.** FastAPI generates `openapi.json`, so share it after P1. Their pages can then be wired to real endpoints instead of mocks.

## 4. First prompt (paste after creating `AGENTS.md` and `docs/PROPOSAL.md`)

```
Read AGENTS.md and docs/PROPOSAL.md. We're building the Synapse backend in /backend
(the existing /frontend is React+Vite, don't touch it).

Phase P0 only: scaffold a FastAPI project with an app factory, pydantic-settings config,
async SQLAlchemy 2.0 + Alembic, docker-compose (postgres with pgvector, redis), CORS for
http://localhost:5173, a /health endpoint, pytest with one passing test, and ruff config.

Before writing code, give me a short plan: folder structure, dependency list, and any
decisions you'd like me to confirm. Wait for my approval, then implement.
Do not add features from later phases.
```

One question that changes the plan: what's your deadline or demo date? It decides whether P3 to P5 are all realistic or whether we should cut scope to P0 to P3 plus a thin ETL.