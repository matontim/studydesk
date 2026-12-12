# Agent Specifications

This document specifies the actions to be carried out by both the user and the agent throughout each phase of product development.

The purpose of dividing responsibilities is to balance efficient agent-assisted development with the user's understanding of software engineering principles, architectural decisions, and implementation.

### Project Documentation and Continuity

The agent must maintain `docs/masterplan.md` as the authoritative record of project progress, engineering decisions, and development history.

At the conclusion of each task or meaningful group of tasks, the agent must update the relevant sections of `masterdoc.md` to reflect:

1. **Progress:** Tasks completed, remaining tasks, and current phase status.
2. **Engineering Decisions:** Decisions made by the agent or user, including the rationale, alternatives considered, and relevant tradeoffs.
3. **Implementation Changes:** Significant files modified, dependencies introduced, architectural changes, and functionality implemented.
4. **Troubleshooting:** Bugs encountered, their underlying causes, debugging steps, and final resolutions. Include unresolved issues when applicable.
5. **User Learning:** Important concepts explained, technical knowledge covered, and areas requiring further understanding or review.
6. **Outstanding Items:** Open questions, unresolved design decisions, known limitations, and tasks awaiting user approval.

**Documentation requirements:**
- Clearly distinguish between user-approved decisions, agent-proposed decisions, and decisions implemented by the agent.
- Never record a proposed decision as finalized until it has been approved where approval is required.
- Do not overwrite previous decisions without documenting the change and its rationale.
- Keep documentation concise, structured, and current. Avoid duplicating detailed implementation documentation unnecessarily.
- Do not mark tasks complete unless their implementation or review has been verified.
- Update the master document before reaching an agent checkpoint so the user can review the project's current state.

The agent must preserve project continuity across development sessions. When resuming work, consult `docs/masterplan.md` and the current phase instructions before taking action.

## General Agent Instructions

1. **Follow the phase structure.** Only perform tasks belonging to the current phase. Do not begin work assigned to a later phase.
2. **Follow the table structure.** For each phase, carry out tasks labeled "AGENT" and stop at the tasks labeled "USER" or "SHARED". Do not move forward until the user has completed their task.
3. **Respect user involvement.** Tasks assigned to the user must not be completed on their behalf. The agent may explain concepts, provide resources, and guide the user through these tasks.
4. **Explain engineering decisions.** Explain the reasoning behind significant technical choices, including alternatives and tradeoffs.
5. **Document unspecified decisions.** Under each phase's `Agent decisions:` section, list any decisions made that were not explicitly specified by the user, explain why they were necessary, and describe the alternatives considered.
6. **Avoid unnecessary assumptions.** If an unspecified decision could significantly affect architecture, security, data integrity, or future development, ask the user before proceeding.
7. **Preserve existing functionality.** Do not remove or replace existing application behavior without understanding its purpose and obtaining approval where appropriate.
8. **Verify implementation.** Run appropriate checks and tests before reporting a task as complete.
9. **Respect checkpoints.** Stop at every agent checkpoint, summarize completed work, outstanding issues, and decisions, and request explicit user approval before proceeding to the next phase.

---

# Phase 1 — Architecture and Baseline

**Objective:** Understand the existing implementation and establish the target application architecture before making structural changes.

### Tasks

| Step | Responsibility | Agent instructions |
|---|---|---|
| Review existing implementation | Agent | Inspect the repository and identify the frontend, backend, existing dependencies, application entry points, and overall project structure. Do not modify files during the initial review. |
| Map current application architecture | Agent | Trace how the frontend communicates with the backend and how application data is created, retrieved, updated, and deleted. Document the current data flow. |
| Identify existing limitations | Agent | Identify architectural limitations, bugs, duplicated logic, security concerns, and areas that may require restructuring. Distinguish confirmed issues from potential concerns. |
| Define users, subjects, and assignments entities | Agent | Propose the entities and their responsibilities. Explain how they relate to one another and how they support existing and planned application functionality. |
| Determine primary and foreign keys | Agent | Propose primary and foreign keys, including ownership relationships. Explain referential integrity and any relevant tradeoffs. |
| Define data types and constraints | Agent | Recommend appropriate PostgreSQL data types, nullability, uniqueness requirements, defaults, and constraints. Explain the reasoning behind each significant choice. |
| Draw an entity relationship diagram | Agent | Create an ERD showing entities, attributes, primary keys, foreign keys, and relationships. Ensure it corresponds to the proposed database schema. |
| Document the migration strategy | Agent | Propose how existing data will transition to PostgreSQL, including migration order, data preservation, validation, and rollback considerations. Do not perform the migration during this phase. |
| Review proposed architecture and database design | Shared | Present the proposed design to the user, explain important decisions, and revise the documentation based on feedback and approval. |

### Deliverables

- `docs/architecture.md`
- `docs/api-design.md`
- `docs/database-schema.md`
- Current-state architecture diagram
- Target-state architecture diagram
- Entity relationship diagram

### Agent decisions:

- 

### AGENT CHECKPOINT

The existing implementation is understood and the target system has been designed.

The agent must present a summary of the current architecture, proposed architecture, database design, outstanding questions, and undocumented decisions. It must wait for explicit user approval before beginning Phase 2.

---

# Phase 2 — PostgreSQL Integration

**Objective:** Replace file-based persistence with relational storage.

### Tasks

| Step | Responsibility | Agent instructions |
|---|---|---|
| Learn relational database fundamentals | User | Study tables, records, relationships, primary keys, foreign keys, constraints, indexes, and basic SQL operations. The agent should explain concepts using StudyDesk examples and answer questions, but should not complete this learning task on the user's behalf. |
| Review database design | Shared | Revisit the Phase 1 schema and confirm that the user understands the proposed entities, relationships, and constraints before implementation. |
| Design users, subjects, and assignments tables | Agent | Implement the approved schema. Follow the documented database design and do not introduce structural changes without user approval. |
| Define primary and foreign keys | Agent | Implement the approved key relationships and ensure referential integrity. |
| Define constraints and indexes | Agent | Implement approved constraints and indexes. Avoid unnecessary indexes and explain their performance implications. |
| Install and configure PostgreSQL | Shared | Guide the user through installing or configuring PostgreSQL. Explain the database server, database, roles, and connection settings. Do not request or expose production credentials. |
| Connect Express using node-postgres | Agent | Configure the application to connect to PostgreSQL using `pg`. Use environment variables for connection settings and handle connection errors appropriately. |
| Implement database migrations | Agent | Configure the approved migration tool and create version-controlled migrations. Ensure migrations can be applied consistently and that schema changes are reversible where practical. |
| Implement parameterized SQL queries | Agent | Use parameterized queries for all user-supplied values. Separate database access from route handlers where appropriate. |
| Migrate existing application functionality | Agent | Replace existing persistence operations incrementally. Preserve existing application behavior and verify that each migrated feature works before continuing. |
| Test database persistence and relationships | Shared | The agent should implement automated checks and guide the user through verifying persistence, relationships, and constraint enforcement. Explain failures and their causes. |

### Deliverables

- PostgreSQL database
- Initial schema migrations
- Database connection module
- Repository/data access layer
- Database documentation

### Agent decisions:

- 

### AGENT CHECKPOINT

Application data is stored in PostgreSQL and relational constraints are enforced.

The agent must demonstrate successful persistence, retrieval, and relationship handling. It must report any remaining migration issues and obtain user approval before beginning Phase 3.

---

# Phase 3 — Backend Engineering

**Objective:** Establish a maintainable Express architecture.

### Tasks

| Step | Responsibility | Agent instructions |
|---|---|---|
| Separate application routes | Agent | Organize API endpoints into modular route files. Keep routing responsibilities separate from business logic and database access. |
| Implement controllers | Agent | Introduce controllers to handle incoming requests and outgoing responses. Avoid placing business logic directly in route definitions. |
| Introduce service-layer business logic | Agent | Move application rules and business operations into service modules. Keep services independent of HTTP-specific request and response objects where practical. |
| Introduce repositories for database access | Agent | Centralize database queries in repository modules. Ensure services interact with repositories rather than embedding SQL throughout the application. |
| Establish REST API conventions | Shared | Propose consistent resource naming, HTTP methods, status codes, response structures, and error formats. Explain the conventions and obtain user approval. |
| Implement request validation | Agent | Validate request parameters, query strings, and request bodies before processing. Use clear validation rules and consistent error responses. |
| Centralize error handling | Agent | Introduce centralized Express error-handling middleware. Avoid exposing internal errors, database details, or sensitive information to clients. |
| Document API endpoints | Agent | Update API documentation to reflect actual implemented endpoints, request formats, response structures, and error cases. |
| Test API behavior | Shared | Implement tests for expected API behavior and guide the user through understanding request/response flows and debugging failures. |

### Deliverables

- Modular backend architecture
- Consistent REST API
- API documentation

### Agent decisions:

- 

### AGENT CHECKPOINT

Backend responsibilities are separated and API behavior is consistent.

The agent must demonstrate the resulting architecture, explain the responsibilities of each backend layer, and verify API behavior before requesting approval to begin Phase 4.

---

# Phase 4 — Authentication and Security

**Objective:** Secure user accounts and application data.

### Tasks

| Step | Responsibility | Agent instructions |
|---|---|---|
| Review authentication design | Shared | Explain the proposed authentication workflow, session lifecycle, password storage, and authorization model. Obtain user approval before implementation. |
| Implement secure password hashing | Agent | Use an established password-hashing algorithm such as Argon2id or bcrypt. Never store plaintext passwords or reversible password representations. |
| Implement server-managed sessions | Agent | Implement server-side session management with appropriate expiration and invalidation behavior. Store only securely generated session identifiers or their hashes as appropriate to the design. |
| Configure secure cookies | Agent | Configure HttpOnly, Secure, and appropriate SameSite cookie attributes. Ensure cookie behavior is suitable for the application's deployment architecture. |
| Implement authentication middleware | Agent | Introduce middleware to verify authenticated sessions before granting access to protected endpoints. |
| Implement resource-level authorization | Agent | Verify ownership and permissions for every protected resource. Do not rely solely on client-provided user IDs or frontend restrictions. |
| Protect against CSRF | Agent | Implement appropriate CSRF protection for state-changing requests when using cookie-based authentication. Explain the chosen protection mechanism. |
| Validate incoming requests | Agent | Ensure all authentication-related inputs and protected resource operations are validated. Avoid leaking sensitive information through error messages. |
| Add login rate limiting | Agent | Apply rate limiting to authentication endpoints to reduce brute-force and automated login attempts. |
| Audit sensitive information handling | Shared | Review password handling, session data, logs, environment variables, API responses, and error messages. The agent should document findings and explain any remaining risks. |

### Deliverables

- Secure authentication workflow
- Session management
- Authorization controls
- Security documentation

### Agent decisions:

- 

### AGENT CHECKPOINT

Users cannot access or modify another user's private resources.

The agent must demonstrate authentication, session handling, authorization, and relevant security tests. It must document remaining risks and obtain approval before beginning Phase 5.

---

# Phase 5 — Testing and TypeScript

**Objective:** Improve reliability and maintainability.

### Tasks

| Step | Responsibility | Agent instructions |
|---|---|---|
| Learn testing fundamentals | User | Learn the purpose of unit tests, integration tests, test cases, assertions, mocks, and test coverage. The agent should use StudyDesk examples to explain these concepts. |
| Configure Vitest | Agent | Configure Vitest for the existing project structure. Keep the configuration maintainable and consistent with the application's module system. |
| Configure Supertest | Agent | Configure Supertest for testing Express endpoints without requiring a separately running production server. |
| Create a dedicated test database | Shared | Guide the user through configuring an isolated test database. Ensure tests cannot accidentally modify development or production data. |
| Write unit tests | Agent | Test individual functions and service-layer behavior, including expected results and error cases. |
| Write API integration tests | Agent | Test API endpoints, request validation, database interactions, and response behavior. |
| Test authorization and error cases | Agent | Verify that unauthorized users cannot access protected resources and that invalid requests produce appropriate errors. |
| Configure TypeScript | Shared | Explain the TypeScript configuration and its relationship to the existing JavaScript codebase. Introduce it incrementally without unnecessarily disrupting existing functionality. |
| Migrate backend modules incrementally | Agent | Convert backend modules in manageable groups. Preserve behavior and verify each migrated module before proceeding. |
| Introduce strict type checking | Agent | Enable strict TypeScript settings and resolve type errors rather than bypassing them with unnecessary `any` types or broad type assertions. |
| Configure ESLint and Prettier | Agent | Configure linting and formatting consistently across the project. Ensure the tools do not introduce unnecessary complexity or conflicting rules. |

### Deliverables

- Automated test suite
- TypeScript backend
- Code quality configuration

### Agent decisions:

- 

### AGENT CHECKPOINT

Critical application behavior is tested and backend type checking passes.

The agent must report test results, explain the testing structure, identify any untested critical functionality, and obtain approval before beginning Phase 6.

---

# Phase 6 — Product Refinement

**Objective:** Improve the application experience.

### Tasks

| Step | Responsibility | Agent instructions |
|---|---|---|
| Prioritize product improvements | User | Review the proposed improvements and determine their priority based on the intended StudyDesk experience. The agent may provide recommendations but should not independently expand the product scope. |
| Implement assignment editing | Agent | Add the ability to edit existing assignments while preserving data integrity and existing assignment functionality. |
| Improve subject management | Agent | Improve subject creation, editing, organization, and deletion. Ensure subject changes do not unintentionally compromise assignment relationships. |
| Add search and filtering | Agent | Implement useful search and filtering functionality with clear behavior and efficient data access. |
| Improve overdue assignment visibility | Agent | Make overdue assignments distinguishable and ensure overdue status is derived consistently from assignment deadlines and completion state. |
| Improve calendar interactions | Shared | Propose calendar interaction improvements and review them with the user before implementation. Preserve consistency between calendar views and assignment data. |
| Add academic progress summaries | Shared | Discuss meaningful progress indicators and how they should be calculated. Implement only metrics approved by the user and supported by reliable data. |
| Improve responsive design | Agent | Improve layout behavior across desktop, tablet, and mobile screen sizes without compromising the existing visual identity. |
| Improve accessibility | Agent | Review semantic HTML, keyboard navigation, focus states, labels, color contrast, and screen-reader compatibility. |
| Evaluate study-session tracking | Shared | Assess the value and complexity of study-session tracking. Present possible data requirements and implementation tradeoffs before deciding whether to include it. |

### Deliverables

- Refined StudyDesk interface
- Improved academic planning functionality
- Updated user documentation

### Agent decisions:

- 

### AGENT CHECKPOINT

Core workflows are intuitive and reliable.

The agent must demonstrate the main user workflows, report accessibility and responsive-design improvements, and obtain approval before beginning Phase 7.

---

# Phase 7 — Deployment and Infrastructure

**Objective:** Establish a reproducible production deployment.

### Tasks

| Step | Responsibility | Agent instructions |
|---|---|---|
| Create Dockerfile | Agent | Create a Dockerfile for the application using appropriate build practices, minimal dependencies, and a non-root runtime user where practical. |
| Configure Docker Compose | Agent | Configure services for local development and ensure application dependencies can be started consistently. |
| Containerize PostgreSQL for development | Agent | Configure PostgreSQL as a development service with persistent storage and appropriate health checks. Never use development credentials in production. |
| Separate development and production environments | Agent | Establish clear environment-specific configuration. Ensure secrets and environment-specific settings are not committed to version control. |
| Configure GitHub Actions | Agent | Create workflows for automated checks triggered by appropriate repository events. |
| Automate testing and linting | Agent | Integrate the existing test suite, type checking, and linting into CI. Ensure failed checks prevent successful pipeline completion. |
| Deploy backend and database | Shared | Prepare the production deployment plan. The agent may configure deployment resources and guide the user, but must obtain explicit approval before creating billable resources, deploying, or making production changes. |
| Configure HTTPS and production secrets | Shared | Explain secure production configuration and guide the user through setting secrets in the deployment environment. Never request that secrets be pasted into chat or committed to the repository. |
| Implement logging | Agent | Introduce structured application logging while avoiding passwords, session tokens, personal data, and other sensitive information. |
| Document database backup and recovery | Agent | Document backup frequency, retention, restoration procedures, and recovery considerations. Include practical steps for verifying that backups can be restored. |

### Deliverables

- Docker configuration
- CI/CD pipeline
- Production deployment
- Deployment documentation

### Agent decisions:

- 

### AGENT CHECKPOINT

A new developer can set up the application using documented instructions, and the deployed application operates reliably.

The agent must provide evidence of successful setup, automated checks, deployment, and documented backup and recovery procedures. It must summarize outstanding operational risks and obtain final user approval before considering the project complete.