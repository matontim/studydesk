# StudyDesk Database Schema (Phase 1 Draft)

**Status:** User-approved Phase 1 design (2026-12-07). No database or migration
has been implemented. Approval covers the design recommendations below; data
import and Phase 2 implementation remain deferred.

## Design goals

- Store users, explicitly created subjects, and assignments as related records.
- Enforce that a subject and its assignments belong to the same user.
- Match the current assignment experience where practical while supporting the
  planned API and account isolation.
- Avoid importing the current plain-text passwords into the target schema.

## Proposed entity relationship diagram

```mermaid
erDiagram
  USERS ||--o{ SUBJECTS : owns
  USERS ||--o{ ASSIGNMENTS : owns
  SUBJECTS ||--o{ ASSIGNMENTS : classifies
  USERS ||--o{ SESSIONS : has

  USERS {
    bigint id PK
    text username UK
    text email UK
    text password_hash
    timestamptz created_at
  }
  SUBJECTS {
    bigint id PK
    bigint user_id FK
    text name
    text color
    timestamptz created_at
  }
  ASSIGNMENTS {
    bigint id PK
    bigint user_id FK
    bigint subject_id FK
    text title
    text description
    date due_date
    text priority
    boolean completed
    timestamptz created_at
    timestamptz updated_at
  }
  SESSIONS {
    bigint id PK
    bigint user_id FK
    text session_token_hash UK
    timestamptz created_at
    timestamptz expires_at
    timestamptz revoked_at
  }
```

The diagram's `1-to-many` lines mean, for example, that a user can own zero or
many subjects, while each subject belongs to exactly one user. A subject is
created explicitly and can have zero assignments. Each assignment is proposed
to require one existing subject.

## Proposed tables and columns

### `users`

| Column | Proposed PostgreSQL type | Null? | Key / constraint | Reason |
|---|---|---:|---|---|
| `id` | `BIGINT GENERATED ALWAYS AS IDENTITY` | No | Primary key | Database-generated stable identifier; other tables can reference it. |
| `username` | `TEXT` | No | Unique after normalization; trimmed length 1–50 | Preserves the current username login while preventing blank or duplicate account names. Case-sensitivity needs user review. |
| `email` | `TEXT` | Yes | Unique after normalization when present | The Master Plan includes email, while the current registration screen does not collect it. Keep it optional until that workflow is decided. |
| `password_hash` | `TEXT` | No | None | Target representation for password verification. It must contain a one-way password hash, never the current plain-text password. Hashing implementation remains scheduled for Phase 4. |
| `created_at` | `TIMESTAMPTZ` | No | Default `now()` | Records when the account was created as an absolute point in time. |

Candidate uniqueness indexes use `lower(btrim(username))` and, when email is
present, `lower(btrim(email))`. This makes case and surrounding spaces
consistent for account lookup. Whether usernames should be case-insensitive is
an open decision.

### `subjects`

| Column | Proposed PostgreSQL type | Null? | Key / constraint | Reason |
|---|---|---:|---|---|
| `id` | `BIGINT GENERATED ALWAYS AS IDENTITY` | No | Primary key | Stable subject identifier. |
| `user_id` | `BIGINT` | No | Foreign key to `users.id` | Gives each subject one owner. |
| `name` | `TEXT` | No | Trimmed length 1–100; unique per user after lowercase/trim normalization | Prevents blank names and accidental duplicate subjects for one user. |
| `color` | `TEXT` | Yes | If present, matches `#RRGGBB` | Allows a custom subject color without requiring one before the UI design is finalized. |
| `created_at` | `TIMESTAMPTZ` | No | Default `now()` | Records subject creation time. |

Add `UNIQUE (user_id, id)` as a composite unique key. Although `id` is already
unique, this key lets the database verify that an assignment's `user_id` and
`subject_id` refer to a subject owned by that same user.

### `assignments`

| Column | Proposed PostgreSQL type | Null? | Key / constraint | Reason |
|---|---|---:|---|---|
| `id` | `BIGINT GENERATED ALWAYS AS IDENTITY` | No | Primary key | Stable identifier for editing and deleting one assignment. |
| `user_id` | `BIGINT` | No | Foreign key to `users.id` | Supports direct user-scoped reads and ownership checks. |
| `subject_id` | `BIGINT` | No | Composite foreign key `(user_id, subject_id)` to `subjects (user_id, id)` | Requires the assignment to use a subject owned by the same user. |
| `title` | `TEXT` | No | Trimmed length 1–200 | Stores the assignment name and prevents blank titles. |
| `description` | `TEXT` | Yes | None | Supports optional detail without forcing the current UI to collect it. |
| `due_date` | `DATE` | No | None | The current form collects a calendar date, not a time. This avoids inventing a time zone for a due date. |
| `priority` | `TEXT` | No | Check value is `high`, `med`, or `low` | Matches the current UI values. A check constraint is simpler to evolve than a PostgreSQL enum. |
| `completed` | `BOOLEAN` | No | Default `FALSE` | Matches the current two-state behavior (`done` or not done). |
| `created_at` | `TIMESTAMPTZ` | No | Default `now()` | Records creation time. |
| `updated_at` | `TIMESTAMPTZ` | No | Default `now()` | Records the last edit; application code must update it on changes. |

The proposed `due_date DATE` choice follows the current `<input type="date">`
control. If assignments need a time of day, use a timestamp with an explicit
time-zone policy instead. The current Due Soon bug caused by JavaScript date
parsing is separate from this database choice and remains a frontend fix.

### `sessions` (planned for authentication)

| Column | Proposed PostgreSQL type | Null? | Key / constraint | Reason |
|---|---|---:|---|---|
| `id` | `BIGINT GENERATED ALWAYS AS IDENTITY` | No | Primary key | Stable row identifier. |
| `user_id` | `BIGINT` | No | Foreign key to `users.id` | Identifies the account that owns the session. |
| `session_token_hash` | `TEXT` | No | Unique | Stores a hash of the session token, not the raw cookie token. Session implementation is Phase 4 work. |
| `created_at` | `TIMESTAMPTZ` | No | Default `now()` | Supports session audit and cleanup. |
| `expires_at` | `TIMESTAMPTZ` | No | Must be later than creation | Defines when the session stops being valid. |
| `revoked_at` | `TIMESTAMPTZ` | Yes | None | Allows logout or administrative revocation to be recorded. |

Study sessions are excluded from the initial schema because they remain an
optional product idea, not a confirmed requirement.

## Relationships, keys, and referential integrity

- **Primary key:** the column that uniquely identifies one row. Each table uses
  a generated `id` so records can be addressed independently of their names.
- **Foreign key:** a database-enforced reference to a row in another table.
  It prevents assignments or subjects from referencing a nonexistent user.
- **Ownership constraint:** assignments carry both `user_id` and `subject_id`.
  The composite foreign key to `(subjects.user_id, subjects.id)` prevents a
  request from associating one user's assignment with another user's subject.
- **Subject deletion:** propose `RESTRICT` while assignments reference a
  subject. This prevents deleting a subject from silently deleting coursework;
  the user would first move or delete its assignments. This policy needs review.
- **User deletion:** no account deletion feature exists today. Recommend
  restricting direct deletion until a transaction can explicitly remove or
  preserve related data according to an approved retention policy.

## Data types, constraints, and indexes

- Use `BIGINT ... IDENTITY` for generated identifiers. It avoids name-based
  keys and leaves ample room for growth.
- Use `TEXT` plus checks for names, titles, colors, and priority. This provides
  readable validation without adding database enum types that are harder to
  evolve.
- Use `DATE` for assignment due dates and `TIMESTAMPTZ` for creation, update,
  expiration, and revocation instants.
- Use `NOT NULL` for required ownership, titles, due dates, priority, completion
  state, and password hashes. Use nullable fields only where absence is valid.
- Add a unique index on normalized subject names within a user, so the same
  user cannot create `Biology` and ` biology ` as separate subjects.
- Add `assignments (user_id, due_date)` for a user's calendar and Due Soon
  queries, and `assignments (user_id, subject_id, due_date)` for subject
  filtering and the ownership foreign key.
- Add a unique index on the session token hash and an index on `sessions.user_id`
  for lookup and cleanup.
- Do not add an index to every column. Indexes speed reads but add storage and
  make writes slightly more expensive; add further indexes when query patterns
  justify them.

## Migration strategy (planned, not performed)

1. **Back up and inventory sources.** Keep a private copy of the ignored
   `users.json` and export browser `localStorage` separately. Do not commit
   credentials or personal assignment data.
2. **Decide what test data to keep.** The inspected `users.json` records contain
   plain-text passwords. Do not copy those values into `password_hash`. Since
   the accounts are test accounts, the recommendation is to recreate them
   after Phase 4 password hashing is implemented. If account preservation is
   required, the timing of hashing must be approved before migration.
3. **Assign ownership to browser assignments.** The one `localStorage`
   assignment list is not linked to a username. Exporting it does not reveal
   which account owns each assignment; the user must choose an owner or discard
   the test data.
4. **Transform the data.** Map `name` to `title`, `due` to `due_date`, and
   `done` to `completed`. Create explicit subject rows for each chosen user's
   distinct subject names, review duplicates, then map each assignment to its
   subject ID.
5. **Load in dependency order.** Create users first, then subjects, then
   assignments. Do not migrate sessions; existing login does not create them.
6. **Validate the result.** Compare row counts and selected records, check that
   all foreign keys resolve, subject ownership matches assignment ownership,
   and required fields and priorities satisfy the constraints.
7. **Keep rollback practical.** Use versioned migrations and a transaction for
   each import. Preserve source backups until the new data is verified. For
   test-only data, resetting the development database is safer than attempting
   a complicated reverse import.

The design was approved at the Phase 1 checkpoint on 2026-12-07. No schema
migration or data import has been performed. Both remain Phase 2 work and will
start only when the user decides to begin that phase.

## Approved design decisions and remaining implementation choices

| Topic | Recommendation | Status / question for review |
|---|---|---|
| Subject lifecycle | Users create subjects explicitly; assignments reference an existing subject. | User-approved (2026-12-07). |
| Subject required on assignment | Require one subject to keep organization consistent. | User-approved (2026-12-07). |
| Completion representation | Use `completed BOOLEAN` for the current two-state feature. | User-approved (2026-12-07). |
| Due date type | Use `DATE` because the UI accepts a date only. | User-approved (2026-12-07). |
| Email | Keep `email` nullable and unique for now. | User-approved (2026-12-07). |
| Account identifiers | Normalize usernames/emails for case-insensitive uniqueness. | User-approved (2026-12-07). |
| Subject deletion | Restrict deletion while assignments reference the subject. | User-approved (2026-12-07). |
| Existing test accounts | Do not import plain-text passwords; recreate after Phase 4 hashing. | User-approved for planning (2026-12-07); no migration performed. |
| Session records | Include the planned `sessions` entity, implement only in Phase 4. | User-approved for schema design (2026-12-07). |

The Phase 1 design review is complete. Before a future data import, decide
whether to preserve current browser assignments and which user should own them.
Before Phase 2 integration, resolve the sequencing between database-backed
accounts and the password hashing intentionally scheduled for Phase 4.
