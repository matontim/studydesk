# StudyDesk Architecture (Phase 1)

This document separates the current implementation from a proposed target.
The target is a design draft; the current code has not been reorganized into it.

## Current architecture

```mermaid
flowchart LR
  subgraph Browser[Browser]
    HTML[HTML page]
    CSS[Stylesheet]
    JS[Vanilla JavaScript]
    LS[(localStorage\nassignments)]
    JS --> HTML
    JS --> CSS
    JS <--> LS
  end

  subgraph Node[Node.js and Express server]
    Static[Allowlisted page routes\n/, /styles.css, /script.js]
    Auth[POST /register\nPOST /login]
    AssignmentAPI[GET and POST\n/assignments/:username]
    Health[GET /test]
    Static --> HTML
    Static --> CSS
    Static --> JS
  end

  Users[(users.json)]
  JS -->|fetch: login and registration| Auth
  Auth <--> Users
  AssignmentAPI <--> Users
  JS -. assignment routes are not called .-> AssignmentAPI
```

### Current responsibilities and data flow

| Part | Current responsibility |
|---|---|
| `index.html` | Defines the login/register screens and assignment interface. |
| `styles.css` | Styles the page. |
| `script.js` | Handles UI events and rendering, sends login/registration requests, and reads/writes assignments in `localStorage`. |
| `server.js` | Serves the page files and implements the health, login, registration, and assignment routes. |
| `users.json` | Stores user records. The inspected test records have `username` and `password`; the assignment API can add an `assignments` field. |
| Browser `localStorage` | Stores the assignment list used by the visible UI under one shared `assignments` key. |

The browser calls `POST /login` and `POST /register`. It does not call the
server's assignment routes. That leaves two separate assignment stores: the
visible UI uses browser storage, while the server routes use `users.json`.

## Security findings

| ID | Finding | Effect / status |
|---|---|---|
| S1 | Login only returns a success response; it does not establish a server-side session. Assignment routes select a user from `:username` and do not verify the caller. | A caller can request or replace another user's assignments by naming that user. Open design issue. |
| S2 | Passwords are stored and compared as plain text in `users.json`. | Passwords are readable wherever the file is accessible. Hashing is recorded for the later authentication/security phase, as planned. |
| S3 | User-entered assignment names and subjects are interpolated into `innerHTML` in the table, Due Soon board, binder labels, and calendar. | Crafted stored values can be interpreted as markup or script when rendered. Use text nodes or safe DOM APIs in a later implementation step. |
| S4 | Registration and assignment request bodies have no application-level validation. | Empty, malformed, or unexpected values can be stored and may break later rendering or processing. |
| S5 | The original `express.static('.')` exposed files from the project root. | Fixed during this review: `server.js` now serves only the page, stylesheet, and script routes. Direct requests for `users.json`, `server.js`, and `package.json` returned 404 in the local inspection. |
| S6 | Registration previously logged the entered password to the console. | Fixed during this review by removing the password log. |

## Data-integrity and reliability findings

| ID | Finding | Effect |
|---|---|---|
| D1 | The UI stores all assignments in one `localStorage` key, without a user key. | Different logins in the same browser share the same visible assignment list. Browser storage is also unavailable on another device. |
| D2 | The server assignment API and UI assignment flow are disconnected. | An assignment added in the UI is not saved to `users.json`; an assignment saved through the API is not loaded by the UI. |
| D3 | `POST /assignments/:username` replaces the entire assignment array and accepts it without validation. | A malformed or stale full-list update can replace valid data. There are no assignment IDs for targeted updates. |
| D4 | JSON persistence rewrites the whole `users.json` file synchronously. | File I/O blocks the event loop. A process failure during a rewrite can leave the file incomplete; multiple server processes have no shared lock or transaction. |
| D5 | Reads assume `users.json` exists, contains valid JSON, and is relative to the process's current working directory. | A missing, malformed, or unexpectedly located file causes route errors; there is no recovery or backup path. |
| D6 | `localStorage` is parsed during script startup without handling invalid JSON. | Corrupt stored text stops the frontend script from initializing. |
| D7 | Due Soon and calendar views are not refreshed after all assignment changes. | The table can show a new/completed/deleted assignment while the side panels remain stale until they are rendered again. |
| D8 | Due Soon compares a date-only value from `new Date(assignment.due)` with the current local time. | Date-only strings are parsed as UTC; an assignment due today can be treated as already past in local time and omitted. |
| D9 | Failure responses generally use HTTP 200 and a `success` boolean. | Clients cannot use standard HTTP status handling consistently. |
| D10 | The assignment model has no enforced schema or constraints. | Required fields, valid priorities, due-date format, and subject ownership are not guaranteed. |
| D11 | `users.json` is listed in `.gitignore` and is not tracked by Git, while the server assumes it already exists. | A fresh checkout has no user-data file, so auth and assignment routes fail until the file is created. |
| D12 | `sqlite3` is listed as a dependency, but the inspected application code does not use it. | It adds installation and maintenance cost without providing the current persistence layer; JSON and browser storage remain in use. |

## Proposed target architecture

The following keeps the supplied client/server split and adds a repository
layer to match the Master Plan's planned database access layer. It is a proposed
layout, not a request to migrate every file now.

```text
studydesk/
├── client/
│   ├── css/
│   ├── js/
│   └── index.html
├── server/
│   └── src/
│       ├── config/
│       ├── routes/
│       ├── controllers/
│       ├── services/
│       ├── repositories/   # proposed addition for SQL/data access
│       ├── middleware/
│       ├── models/
│       ├── database/
│       └── app.js
├── tests/
├── docs/
├── docker-compose.yml
├── package.json
├── README.md
└── .env.example
```

| Folder/file | Proposed responsibility |
|---|---|
| `client/` | Browser files only: HTML, CSS, and frontend JavaScript. |
| `server/src/app.js` | Configure Express, shared middleware, routes, and error handling. |
| `config/` | Load and validate runtime configuration. |
| `routes/` | Map HTTP method and path to a controller. |
| `controllers/` | Read request inputs and return HTTP responses. |
| `services/` | Apply application rules, such as assignment ownership and completion behavior. |
| `repositories/` | Read and write application records through SQL. This proposed folder makes the database access boundary explicit. |
| `middleware/` | Shared request processing such as authentication, validation, and error handling. |
| `models/` | Define or describe application data shapes; exact role depends on whether the project uses plain JavaScript/TypeScript types or a model library. |
| `database/` | PostgreSQL connection setup and migration support. |
| `tests/` | Unit and API integration tests, when that phase begins. |
| `docs/` | Architecture, current API documentation, API design, and database schema. |

The intended request path is:

```text
Browser -> route -> controller -> service -> repository -> PostgreSQL
Browser <- response <- controller <- service <- repository <- PostgreSQL
```

The controller handles HTTP details, the service owns application behavior,
and the repository owns database queries. This keeps SQL out of route handlers
and lets each layer have one clear job.

### Subject design decision

Subjects are created explicitly by the user, independently of assignments. A
subject can therefore exist before it has any assignments, and each assignment
will refer to an existing subject rather than creating one implicitly from a
free-text subject name. This supports flexible subject setup and avoids
accidental duplicate subjects caused by spelling or capitalization differences.

## Decisions still open

- Whether registration requires an email address.
- What subject fields users can edit, and what happens to linked assignments if a subject is deleted.
- Whether assignment completion is represented as a boolean or a status value.
- Whether `models/` describes plain data shapes or uses a model library.
- Which session implementation and cookie settings to use in the authentication phase.
- Whether due dates are calendar dates or timestamps with a time zone.
