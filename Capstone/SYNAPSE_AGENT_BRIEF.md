# Synapse — Agent Project Brief

## 1. Purpose

**Synapse** is an AI-driven talent and academic collaboration platform intended to bridge the gap between higher education and industry requirements.

The platform connects three primary groups:
- **Students** seeking career direction, skill-gap analysis, and relevant opportunities.
- **Academicians / faculty** seeking industrial training, faculty development programs (FDPs), consultancy work, and research partnerships.
- **Companies / recruiters** seeking entry-level talent with relevant, verified skills.

The product should be understood as a competency-oriented collaboration ecosystem, not merely a conventional job board.

## 2. Problem Statement

The proposal identifies three core problems:

1. **Student misalignment:** Students often lack visibility into concrete industry requirements. Their career plans and resumes may not align with roles or Applicant Tracking Systems (ATS).
2. **Recruitment inefficiency:** Recruiters struggle to find entry-level candidates with specific, verified competencies. Keyword matching is brittle and does not reliably measure contextual skill relevance.
3. **Academic isolation:** Faculty lack dedicated channels for industrial sabbaticals, FDPs, consultancy projects, and collaboration with companies.

Synapse aims to connect academic capabilities with current industry demand and make the gaps actionable.

## 3. Main User Groups

### Students
Expected platform capabilities:
- Maintain a student profile and skills information.
- Have profile/resume text analyzed for relevant skills.
- Compare their skills with role requirements using semantic matching.
- View a match score and missing-skill analysis for a target role.
- Receive relevant learning-program or workshop recommendations.

### Academicians
Expected platform capabilities:
- Access a faculty-oriented portal.
- Discover or apply for industrial sabbaticals.
- Discover or apply for Faculty Development Programs (FDPs).
- Respond to consultancy requests for proposals (RFPs).
- Participate in academic–industry research and consultancy partnerships.

### Corporate recruiters
Expected platform capabilities:
- Publish entry-level job opportunities.
- Search/filter candidates by relevant skills.
- Use semantic candidate-to-role matching rather than relying only on keywords.
- Access premium capabilities such as advanced semantic filtering, ATS-related features, and credential verification.

> These are product capabilities described or implied by the proposal. Exact screens, permissions, and workflows still need to be defined.

## 4. Core Functional Modules

### 4.1 Semantic Skill Matching
- Use NLP and sentence-transformer models to encode student profiles and job descriptions as vector embeddings.
- Compare profiles and role requirements semantically, not only through exact keyword matches.
- Example from the proposal: experience with “Deep Learning” may be contextually relevant to an “AI Engineer” role.
- The backend should expose match results through an API.

### 4.2 Intelligent Gap Analysis
- Identify role requirements not sufficiently represented in a student's profile.
- Present a match score and a clear list of missing or weak skills.
- Recommend relevant third-party courses or internal industry workshops.
- The proposal gives a hypothetical example of a 70% match with a missing cloud certification; this is illustrative, not a fixed threshold or algorithm.

### 4.3 The Academician Loop
- Provide a dedicated faculty collaboration area.
- Support opportunities such as industrial sabbaticals, FDPs, consultancy RFPs, and industry research projects.
- Allow faculty to discover and apply for appropriate opportunities.
- Detailed workflow, review, and approval rules are not specified in the proposal.

### 4.4 Automated Market Intelligence
- Periodically collect public job postings and course-provider/API data.
- Use an ETL process: extract, transform, and load collected data.
- Use Playwright for dynamic, JavaScript-heavy public career portals and Celery for scheduled/background work.
- Feed cleaned market data into the platform's matching and recommendation capabilities.
- Respect applicable website terms, access rules, and data-protection requirements; the proposal does not define the precise sources or refresh schedule.

## 5. Proposed Technology Stack

The following technologies are specified in the proposal. Treat them as the proposed stack, not proof that they have already been implemented.

| Layer | Proposed technologies | Purpose |
|---|---|---|
| Frontend | React.js, Tailwind CSS | Responsive dashboards for students, faculty, and recruiters |
| Backend API | Python, FastAPI | Authentication, REST endpoints, routing, and ML integration |
| ML / NLP | Hugging Face, Sentence Transformers, spaCy | Embeddings, semantic matching, and named-entity recognition (NER) for resume parsing |
| Database | PostgreSQL | Relational records, users, and authorization-related data |
| Vector search | pgvector; Pinecone is also shown as an option in the architecture diagram | Similarity search over embeddings |
| Background processing / ETL | Celery, Playwright | Scheduled tasks and automated data collection |

### Architecture note
The proposal describes a microservices-oriented, scalable system and depicts:
- React client dashboards calling the FastAPI backend.
- FastAPI coordinating authentication, REST requests, and routing.
- An AI/ML engine using Sentence Transformers to produce embeddings.
- PostgreSQL for relational data and pgvector (or Pinecone as an alternative shown in the diagram) for vector similarity search.
- An ETL pipeline using Celery and Playwright to collect data from external job boards and APIs.

The proposal does not settle every deployment detail. In particular, **pgvector and Pinecone should be treated as alternatives unless a later implementation decision says otherwise**. Do not silently add infrastructure or claim that a technology is already deployed.

## 6. High-Level Data Flow

### Semantic matching flow
1. A student profile/resume or a job description is submitted to the platform.
2. The backend validates the request and obtains the relevant text.
3. NLP processing may extract named entities and skills from resume text.
4. A Sentence Transformer generates an embedding for the profile and/or role description.
5. The system compares vectors using cosine similarity or a defined ranking method.
6. The API returns a match result.
7. The gap-analysis logic compares the student's represented skills with role requirements.
8. The platform returns missing/weak skills and relevant learning recommendations.

Steps 3–8 describe a reasonable implementation of the proposal's stated capabilities. The exact model, schema, scoring formula, thresholds, and recommendation algorithm remain to be decided.

### Market-intelligence flow
1. Celery schedules a background collection task.
2. Playwright retrieves data from permitted public career pages; APIs may also provide job/course data.
3. The ETL process extracts, cleans, normalizes, and validates records.
4. Structured records are saved to the database.
5. Updated role/skill information becomes available to search, matching, and recommendation services.

The proposal does not specify source websites, schemas, deduplication policy, retry policy, or update frequency.

## 7. Agent Instructions

When working on this project, an AI coding agent should:

1. **Treat this document as the project brief.** Preserve the purpose and three user groups.
2. **Inspect the existing repository before proposing or making structural changes.** Do not assume a codebase, file tree, or implementation already exists.
3. **Distinguish implemented behavior from planned behavior.** Verify code and configuration before claiming a feature exists.
4. **Prefer the proposed stack**—React, Tailwind CSS, FastAPI, PostgreSQL, Sentence Transformers/Hugging Face, spaCy, Celery, Playwright, and a vector-search option—unless the repository or project owner indicates otherwise.
5. **Do not silently decide unresolved architecture questions.** Examples include pgvector versus Pinecone, authentication method, role/permission rules, embedding model, scoring formula, database schema, deployment setup, and data-source policy. Identify the decision and ask when it blocks implementation.
6. **Build in small, testable increments.** Explain the intended change, implement it, and add or update tests where practical.
7. **Keep role-based access in mind.** Student, faculty, and recruiter views should be distinct, with server-side authorization rather than UI-only restrictions.
8. **Handle personal data carefully.** Resume/profile data can be sensitive. Avoid logging unnecessary personal information, validate uploads and inputs, and apply appropriate access controls.
9. **For external data collection,** use permitted sources, honor site terms and applicable rules, and make collection scheduled, resilient, and observable.
10. **Avoid overengineering.** Implement the smallest complete slice that advances a stated requirement; do not add unrelated services or dependencies without justification.
11. **Document assumptions and setup.** Keep environment variables out of source control, provide an example environment file without secrets, and document local setup and tests when creating the project.
12. **Report gaps honestly.** If a requested feature depends on an unspecified business rule or unavailable external service, state the limitation and propose a small set of options.

## 8. Build in phases (one phase = one agent session = one PR)

| Phase                          | Scope                                                                                                                                                  | Done when                                                 |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------- |
| **P0 Scaffold**                | App factory, pydantic-settings, `docker-compose` (Postgres+pgvector, Redis), async DB, Alembic, CORS for the Vite dev origin, `/health`, pytest + ruff | `docker compose up` works and `/docs` loads               |
| **P1 Auth & users**            | Roles (student / faculty / recruiter / admin), institution (tenant) model, signup, login, refresh, `/me`, password hashing, JWT                        | The existing `/login` and `/signup` pages work against it |
| **P2 Profiles & skills**       | Skill taxonomy, student/faculty/recruiter profiles, resume upload, spaCy NER parsing                                                                   | Upload a resume and get extracted skills back             |
| **P3 Matching & gap analysis** | Job model, embeddings stored in a pgvector column, cosine-similarity match endpoint, gap analysis (match % plus missing skills)                        | `GET /matches` returns ranked jobs with a gap list        |
| **P4 ETL**                     | Celery + beat, Playwright scraper for one or two job sources, then normalize, embed and upsert                                                         | A scheduled task populates jobs                           |
| **P5 Academician loop**        | CRUD for sabbaticals, consultancy RFPs and FDPs, plus applications                                                                                     | Faculty can apply to an RFP                               |
| **P6 Recommendations**         | Course catalog and gap-to-course suggestions (affiliate tracking can be a stub)                                                                        | Gaps return course suggestions                            |
## 9. Open Questions

Before making major implementation decisions, clarify where relevant:

- Which authentication approach and identity-provider requirements apply?
- What exact roles and permissions are required for students, faculty, recruiters, and institutional administrators?
- Will vector search use PostgreSQL + pgvector or Pinecone?
- Which embedding model will be used, and how will it be evaluated?
- How is the match score calculated, calibrated, and explained to users?
- How are required skills represented, extracted, and verified?
- Which job boards and course APIs are approved data sources?
- How often should external data refresh, and what are the retry/deduplication rules?
- What are the workflows for faculty applications, RFPs, approvals, and project completion?
- Which ATS capabilities and credential-verification providers are in scope?
- What deployment target, budget, privacy requirements, and retention policy apply?


## 10. Decisions (resolved, do not re-ask)
- Scope: backend only. /frontend belongs to another team; read it, never edit it.
- Architecture: modular monolith (one FastAPI app) plus a separate Celery worker process. No other services.
- Vector search: PostgreSQL + pgvector. Pinecone is NOT used.
- Auth: email + password, JWT access and refresh tokens, argon2 hashing, no external IdP.
- Roles: student, faculty, recruiter, admin. Institution = tenant. Authorization enforced server-side via dependencies.
- Embedding model: sentence-transformers all-MiniLM-L6-v2 (384 dims).
- Match score: cosine similarity between profile and job embeddings, scaled to 0-100. Gap analysis = required skills below a configurable similarity threshold. Document the formula in code.
- Job data: start with seeded sample jobs. Add one scraper later, only for a source that permits it.
- Out of scope for MVP: payments, affiliate tracking, licensing tiers, credential verification, ATS integrations.
- Build order: phases P0-P6 as listed in AGENTS.md.