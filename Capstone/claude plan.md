Here's the full setup in order, starting with the git workflow since you're new to it.

## Step 1: Branch workflow

```bash
git clone https://github.com/AartRai/Autonomous-Talent-Career-Architecture-Platform.git
cd Autonomous-Talent-Career-Architecture-Platform
git checkout -b backend/init        # creates and switches to your branch
```

You need write access to push. If you get a permission error, ask Aart to add you as a collaborator, or fork the repo and clone your fork instead.

Day-to-day loop:

```bash
git status                          # always check what's changed first
git add backend/                    # add only your folder, not "."
git commit -m "feat: scaffold FastAPI app"
git push -u origin backend/init     # first push; later just `git push`
```

Staying in sync with the frontend team (do this every few days, and before your final merge):

```bash
git fetch origin
git merge origin/main
```

Since you only touch `backend/` and they only touch `frontend/`, conflicts should be rare. When you're ready, open a Pull Request from `backend/init` into `main` on GitHub. Consider one branch per phase (`backend/auth`, `backend/matching`) so each PR stays small.

## Step 2: Keep agent files out of git

Don't edit the shared `.gitignore`, since the frontend team uses it too. Use a local-only exclude file instead. It's never committed, and nobody else sees it:

```bash
cat >> .git/info/exclude <<'EOF'
AGENTS.md
CLAUDE.md
.claude/
.cursor/
.agent/
EOF
```

Also create `backend/.gitignore` (a new file, so it won't clash with anyone) containing:

```
.venv/
__pycache__/
.env
*.pyc
.pytest_cache/
.ruff_cache/
```

Run `git status` after creating your agent files. If `AGENTS.md` or `.agent/` shows up, the exclude didn't work.

## Step 3: Give the agent the project context

Create `.agent/PROJECT.md` (the "what and why") and a short root `AGENTS.md` (the "rules"). Copy the PDF's text into `.agent/PROPOSAL.md` too, as the source of truth.

**`.agent/PROJECT.md`**

```markdown
# Synapse: AI-driven talent & academic collaboration platform

## Problem
Graduates lack industry-ready skills, companies retrain hires, and faculty have
no channel to engage with industry. Job boards rely on brittle keyword matching.

## What we're building
A multi-tenant portal connecting students, faculty (academicians) and recruiters.
It maps verified skills to job requirements using semantic embeddings, and shows
gap analysis with learning recommendations.

## Users / roles
- Student: profile, resume upload, skill matching, gap analysis, course suggestions
- Faculty: apply for industrial sabbaticals, consultancy RFPs, FDPs
- Recruiter: post roles, view semantic matches (premium tier = advanced filters)
- Institution admin: dashboards over their students (tenant = institution)

## Core modules
1. Semantic skill matching: Sentence Transformers embeddings, pgvector cosine search
2. Gap analysis: match % plus missing skills, mapped to courses/workshops
3. Resume parsing: spaCy NER to extract skills
4. Market intelligence ETL: Celery + Playwright scrape public job postings, embed, store
5. Academician Loop: CRUD for sabbaticals, RFPs, FDPs and applications

## Stack
FastAPI, SQLAlchemy 2.0 async, Alembic, PostgreSQL + pgvector (no Pinecone),
Redis, Celery, Playwright, HuggingFace sentence-transformers, spaCy.
Frontend (separate, other team): React + Vite + Tailwind in /frontend. Do not modify.

## Data flow
React -> FastAPI (auth, REST) -> ML engine (embeddings) -> pgvector.
Celery+Playwright -> external job boards -> raw text -> embeddings -> Postgres.

## Scope
MVP: auth, profiles/skills, resume parsing, matching, gap analysis, basic ETL,
academician CRUD. Out of scope: payments, affiliate tracking, licensing tiers
(documented only).

## Frontend today
Pages: /, /login, /signup, /about, /features. Backend must serve login/signup first.
```

**`AGENTS.md`** (root)

```markdown
# Agent rules
- Read .agent/PROJECT.md before any task. Source proposal: .agent/PROPOSAL.md.
- Work ONLY in /backend. Never edit /frontend (read it to infer API needs).
- API prefix /api/v1. Layers: routers/ -> services/ -> models/, schemas/ (Pydantic v2).
- Async everywhere, full type hints, Alembic for every schema change.
- Tests (pytest) required for each endpoint. Run ruff + pytest before finishing.
- No new dependencies without asking. One phase per session; don't build ahead.
- Always propose a plan and wait for approval before writing code.
- Never commit secrets; config via env vars (.env.example only).
```

## Step 4: Start the agent (run it from the repo root)

**Session 1 is orientation only, with no code.** Paste:

```
Read AGENTS.md, .agent/PROJECT.md and .agent/PROPOSAL.md. Then skim /frontend
(read-only). Reply with: (1) your understanding of the product in 5 lines,
(2) the API endpoints the current frontend implies, (3) any ambiguities or
questions for me. Do not write code.
```

Correct anything it got wrong, and update `PROJECT.md` if you spot gaps. This is the cheapest point to fix misunderstandings.

**Session 2 is Phase P0 (scaffold).** Use the P0 prompt from my previous message. Review the plan it proposes, approve it, then let it build. Test it with `docker compose up` and check that `/docs` loads. Commit, push, and move on to P1 (auth).

If you want, I can write the P1 (auth) prompt next, including the request/response shapes the frontend's login and signup pages will need.