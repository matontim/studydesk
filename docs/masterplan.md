# StudyDesk — Master Development Plan

**Project owner:** Madeline Matonti  
**Project:** StudyDesk  
**Status:** Active development  
**Development approach:** Architecture-first, incremental implementation  
**Database:** PostgreSQL  
**Primary objective:** Balance software engineering development with product quality.

---

# 1. Project Vision

StudyDesk is a centralized academic planning application designed to help university students organize assignments, subjects, and academic deadlines.

The project is being developed as both:

1. A practical application intended to solve an everyday student problem.
2. A full-stack software engineering project demonstrating application architecture, database engineering, security, testing, and deployment.

The goal is to build an application that is useful, maintainable, secure, and professionally presentable.

# 2. Current Project Status

## Existing implementation

The project began with:

- HTML
- CSS
- Vanilla JavaScript
- Node.js
- Express
- JSON-based persistence
- Browser localStorage

Existing functionality includes:

- Assignment creation and management
- Subject organization
- Assignment completion
- Due Soon bulletin board
- Weekly and monthly calendar
- User registration and login interfaces

**Important:** The exact implementation, data flow, and security controls still need to be verified against the latest repository. This is the preliminary baseline.

### Authentication page visual refresh — 2026-12-11

- Updated the welcome, sign-in, and registration views to use a responsive
  planner-book layout inspired by the user-provided visual references.
- Kept the existing account endpoints and form actions; registration/sign-in
  mode changes now also update the heading and retain flex-form layout.
- Agent design decision: create the planner spread with CSS and native text
  decoration so it remains lightweight and adapts to narrow screens without
  introducing image assets or dependencies.

## Current development phase

**Phase 1 — Architecture and Baseline**

No new major architecture or database implementation should be considered complete yet.

Immediate priorities:

1. Obtain the latest repository source code.
2. Run and inspect the application.
3. Map the existing architecture.
4. Audit current data storage.
5. Identify bugs and security limitations.
6. Design the target architecture.
7. Prepare the PostgreSQL schema.

# 3. Target Technology Stack

| Area | Technology | Status |
|---|---|---|
| Frontend | HTML, CSS, JavaScript | Existing |
| Backend | Node.js, Express | Existing |
| Database | PostgreSQL | Planned |
| Database driver | node-postgres | Planned |
| Migrations | node-pg-migrate | Planned |
| Backend language | TypeScript | Planned |
| Testing | Vitest, Supertest | Planned |
| Code quality | ESLint, Prettier | Planned |
| Containerization | Docker | Planned |
| CI/CD | GitHub Actions | Planned |

Technology choices may be adjusted when justified by the architecture.

# 4. Development Roadmap

## Phase 1 — Architecture and Baseline

**Objective:** Understand the existing application before changing it.

Tasks:
Repository preparation
[x] Verify the current application runs locally
[x] Create a development branch
[x] Inspect current JSON and localStorage usage
[x] Document existing API endpoints

Architecture
[x] Draw the current frontend/backend architecture
[x] Identify security and data-integrity problems
[x] Define the proposed backend folder structure
[x] Create an initial API specification

Database design
[x] Define users, subjects, and assignments entities
[x] Determine primary and foreign keys
[x] Define data types and constraints
[x] Draw an entity relationship diagram
[x] Document the migration strategy

**Current status:** The user reviewed and approved the Phase 1 schema design
after the agent explained the key relationships and tradeoffs. No database or
migration implementation has begun.

### Phase 1 work record — 2026-12-07

- The user created and synced the `phase-1-architecture` development branch.
- The current application was run and inspected through its local page and
  health endpoint. The public page, stylesheet, script, and health route
  responded; project files such as `users.json` returned 404 after the static
  file exposure was fixed.
- Current API behavior, frontend/backend architecture, and security and
  data-integrity findings are recorded in `docs/api-documentation.md` and
  `docs/architecture.md`. The target API and architecture remain proposals in
  `docs/api-design.md` and `docs/architecture.md`.
- Troubleshooting: `rg` was not installed in the user's terminal, so the same
  source search was run with standard `grep`. During Git sync, the branch had
  local and remote commits; fetching exposed the divergence, the user rebased,
  and then confirmed that Git was synced.
- Workflow troubleshooting: the project file is named `AGENT.md` (singular),
  not `AGENTS.md`. The user confirmed `docs/masterplan.md` as the authoritative
  progress record.
- Concepts covered include browser `fetch()` versus Express `req`/`res`,
  browser `localStorage` versus server JSON storage, and the distinction
  between an API and REST-style conventions. The schema draft introduces
  primary keys, foreign keys, and ownership constraints for review.
- Existing fixes include restricting static routes to public page files,
  correcting the assignment route's `req` variable, removing the undefined
  `loadAssignments()` call, and removing a password console log.
- No PostgreSQL schema or data migration has been implemented. The schema
  design was approved at the Shared checkpoint; implementation remains deferred
  until the user decides how and when to begin Phase 2.

Deliverables:
- `docs/architecture.md`
- `docs/api-design.md`
- `docs/database-schema.md`
- Current-state architecture diagram
- Target-state architecture diagram

Completion criteria: The existing implementation is understood and the target system has been designed.

### Agent decisions and proposals

| Topic | Decision / rationale | Status |
|---|---|---|
| Master project record | Use `docs/masterplan.md` as the authoritative progress record, as confirmed by the user. | User-approved |
| Subject creation | Subjects are explicitly created and exist independently of assignments. | User-approved |
| Database identifiers | Use generated `BIGINT` primary keys so names can change without changing references. | User-approved at Phase 1 checkpoint |
| Assignment due date | Use PostgreSQL `DATE` to match the date-only UI. | User-approved at Phase 1 checkpoint |
| Assignment subject ownership | Use a composite foreign key so assignment and subject ownership cannot differ. | User-approved at Phase 1 checkpoint |
| Assignment completion | Use `completed BOOLEAN` for the current two-state behavior. | User-approved at Phase 1 checkpoint |
| Subject deletion | Restrict deletion while assignments reference it. | User-approved at Phase 1 checkpoint |
| Test account migration | Do not import plain-text passwords; recreate test accounts after Phase 4 hashing. | User-approved for planning; no migration performed |

### Outstanding implementation decisions

- Whether to preserve current browser assignments and which user should own them.
- How to sequence database-backed accounts with the password hashing scheduled for Phase 4.
- Which subject editing controls and color choices to expose in the UI.
- How Phase 2 database integration will work with Phase 4 password hashing without importing or retaining plain-text test passwords.

## Phase 2 — PostgreSQL Integration

**Objective:** Replace file-based persistence with relational storage.

Tasks:
- [ ] Learn relational database fundamentals.
- [ ] Design users, subjects, and assignments tables.
- [ ] Define primary and foreign keys.
- [ ] Define constraints and indexes.
- [ ] Install and configure PostgreSQL.
- [ ] Connect Express using node-postgres.
- [ ] Implement database migrations.
- [ ] Implement parameterized SQL queries.
- [ ] Migrate existing application functionality.
- [ ] Test database persistence and relationships.

Deliverables:
- PostgreSQL database
- Initial schema migrations
- Database connection module
- Repository/data access layer
- Database documentation

Completion criteria: Application data is stored in PostgreSQL and relational constraints are enforced.

## Phase 3 — Backend Engineering

**Objective:** Establish a maintainable Express architecture.

Tasks:
- [ ] Separate application routes.
- [ ] Implement controllers.
- [ ] Introduce service-layer business logic.
- [ ] Introduce repositories for database access.
- [ ] Establish REST API conventions.
- [ ] Implement request validation.
- [ ] Centralize error handling.
- [ ] Document API endpoints.
- [ ] Test API behavior.

Deliverables:
- Modular backend architecture
- Consistent REST API
- API documentation

Completion criteria: Backend responsibilities are separated and API behavior is consistent.

## Phase 4 — Authentication and Security

**Objective:** Secure user accounts and application data.

Tasks:
- [ ] Implement secure password hashing.
- [ ] Implement server-managed sessions.
- [ ] Configure secure cookies.
- [ ] Implement authentication middleware.
- [ ] Implement resource-level authorization.
- [ ] Protect against CSRF.
- [ ] Validate incoming requests.
- [ ] Add login rate limiting.
- [ ] Audit sensitive information handling.

Deliverables:
- Secure authentication workflow
- Session management
- Authorization controls
- Security documentation

Completion criteria: Users cannot access or modify another user's private resources.

## Phase 5 — Testing and TypeScript

**Objective:** Improve reliability and maintainability.

Tasks:
- [ ] Configure Vitest.
- [ ] Configure Supertest.
- [ ] Create a dedicated test database.
- [ ] Write unit tests.
- [ ] Write API integration tests.
- [ ] Test authorization and error cases.
- [ ] Configure TypeScript.
- [ ] Migrate backend modules incrementally.
- [ ] Introduce strict type checking.
- [ ] Configure ESLint and Prettier.

Deliverables:
- Automated test suite
- TypeScript backend
- Code quality configuration

Completion criteria: Critical application behavior is tested and backend type checking passes.

## Phase 6 — Product Refinement

**Objective:** Improve the application experience.

Tasks:
- [ ] Implement assignment editing.
- [ ] Improve subject management.
- [ ] Add search and filtering.
- [ ] Improve overdue assignment visibility.
- [ ] Improve calendar interactions.
- [ ] Add academic progress summaries.
- [ ] Improve responsive design.
- [ ] Improve accessibility.
- [ ] Evaluate study-session tracking.

Deliverables:
- Refined StudyDesk interface
- Improved academic planning functionality
- Updated user documentation

Completion criteria: Core workflows are intuitive and reliable.

## Phase 7 — Deployment and Infrastructure

**Objective:** Establish a reproducible production deployment.

Tasks:
- [ ] Create Dockerfile.
- [ ] Configure Docker Compose.
- [ ] Containerize PostgreSQL for development.
- [ ] Separate development and production environments.
- [ ] Configure GitHub Actions.
- [ ] Automate testing and linting.
- [ ] Deploy backend and database.
- [ ] Configure HTTPS and production secrets.
- [ ] Implement logging.
- [ ] Document database backup and recovery.

Deliverables:
- Docker configuration
- CI/CD pipeline
- Production deployment
- Deployment documentation

Completion criteria: A new developer can set up the application using documented instructions, and the deployed application operates reliably.

# 5. Proposed Database Entities

Initial entities:

### Users
- id
- username
- email
- password_hash
- created_at

### Subjects
- id
- user_id
- name
- color
- created_at

### Assignments
- id
- user_id
- subject_id
- title
- description
- due_at
- priority
- status
- created_at
- updated_at

### Sessions
- id
- user_id
- session_token_hash
- expires_at

### Optional: Study Sessions
- id
- user_id
- subject_id
- started_at
- ended_at

The schema is preliminary. Relationships, constraints, deletion behavior, and data types must be finalized during Phase 1.

# 6. Working Method

Every development task follows six steps:

1. Understand the concept.
2. Design the implementation.
3. Implement the feature.
4. Test the behavior.
5. Document the decision.
6. Review and confirm completion.

Do not move forward solely because code has been written. Understanding and verification are required.

## Teaching principles

- Explain technical concepts in accessible language.
- Introduce one major concept at a time.
- Use StudyDesk examples rather than unrelated exercises.
- Explain why technologies are being used.
- Provide diagrams when architecture becomes complicated.
- Encourage independent implementation.
- Explain errors and debugging rather than simply replacing code.
- Include short knowledge checks.
- Avoid overwhelming the project owner with entire-phase instructions.

## Learning and troubleshooting process

The project owner should be able to explain the work, not only show the final
code. Each concept should be introduced with a StudyDesk example, a short
explanation of its terminology, and a small opportunity to inspect or try it
before implementation choices are finalized. When useful, provide the exact
terminal command and explain what each important part does. If a tool is not
installed, offer a familiar alternative and explain the difference.

Use this troubleshooting sequence when something fails:

1. Record the exact symptom, command or action, and error message.
2. Identify which part of the system is involved: browser, local storage,
   network request, Express route, file storage, database, or environment.
3. Trace the relevant data or request from its starting point to its result.
4. State a likely cause and what evidence would confirm or disprove it.
5. Run the smallest safe check that answers that question.
6. Make a focused change after the cause is understood.
7. Repeat the same check and inspect the resulting changes.
8. Record the cause, resolution, verification, and any remaining limitation.

For each significant investigation, keep a short learning record:

| Item | Notes |
|---|---|
| Problem or question | What the user observed or wanted to understand. |
| Evidence | Relevant code, command output, request/response, or application behavior. |
| Hypothesis | The suspected cause and why it seemed plausible. |
| Attempt | What the project owner tried and what happened. |
| Resolution | What changed, or why the issue remains open. |
| Verification | How the result was checked and what the check established. |
| Learning | The concept or tool the project owner can now explain. |

Use test data during investigation. Do not include passwords, tokens, or private
user data in commands copied to public notes or portfolio material. Distinguish
what was inspected from what was actually run or verified.

### Portfolio explanation

When describing the engineering process on the project website, explain the
problem, the evidence gathered, the options considered, the decision and its
tradeoffs, and how the result was verified. Include a lesson learned and note
unfinished work. Keep claims proportional to the checks that were performed;
do not present a design draft as implemented or an unrun test as passing.

# 7. Chat Organization

Use separate conversations for each phase:

- StudyDesk — Phase 1: Architecture & Baseline
- StudyDesk — Phase 2: PostgreSQL
- StudyDesk — Phase 3: Backend Engineering
- StudyDesk — Phase 4: Authentication & Security
- StudyDesk — Phase 5: Testing & TypeScript
- StudyDesk — Phase 6: Product Refinement
- StudyDesk — Phase 7: Deployment & Infrastructure

Each conversation should begin by consulting this master plan and the latest project files.

At the end of each phase, update:
- Completed tasks
- Important technical decisions
- Concepts learned
- Bugs or outstanding issues
- Remaining work
- Recommended next steps

# 8. Engineering Decision Log

Record important decisions here as they are made.

| Decision | Status |
|---|---|
| Retain Express | Proposed |
| Use PostgreSQL | Selected |
| Create subjects explicitly, independently of assignments | Selected — assignments will reference an existing subject. |
| Use node-postgres initially | Proposed |
| Use relational migrations | Proposed |
| Gradually migrate backend to TypeScript | Proposed |
| Use server-managed sessions | Proposed |
| Introduce Docker | Planned |
| Introduce GitHub Actions | Planned |

Record the reasoning and date whenever a decision is finalized or changed.

# 9. Progress Tracker

| Phase | Status |
|---|---|
| 1. Architecture & Baseline | Complete — current application and target design reviewed and approved at the Shared checkpoint. Phase 2 has not started and awaits the user's direction. |
| 2. PostgreSQL | Not started |
| 3. Backend Engineering | Not started |
| 4. Authentication & Security | Not started |
| 5. Testing & TypeScript | Not started |
| 6. Product Refinement | Not started |
| 7. Deployment & Infrastructure | Not started |

# 10. Long-Term Portfolio Objective

StudyDesk should ultimately demonstrate:

- Full-stack software engineering
- Relational database design and SQL
- REST API development
- Secure application architecture
- Automated testing
- TypeScript
- Docker and CI/CD
- Deployment and operational practices
- Product design and iterative development

The final portfolio presentation should include:

- Project overview
- Application screenshots
- Architecture diagram
- Entity relationship diagram
- Technology stack
- Engineering decisions
- Testing strategy
- Deployment instructions
- Challenges and lessons learned

**Guiding principle: Build something useful, understand how it works, and be able to explain every important engineering decision.**
