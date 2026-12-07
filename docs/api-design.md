# StudyDesk API Design (Initial Draft)

**Status:** Proposed for Phase 1 review. This is a starting point for discussion,
not an implemented or final API contract. The current routes are documented in
`api-documentation.md`.

## Design goals

- Put application endpoints under `/api`.
- Represent users, subjects, and assignments as resources.
- Create subjects explicitly; assignments reference an existing subject.
- Use the authenticated session to determine which user's data is being read
  or changed. Do not accept a username in an assignment URL as proof of access.
- Return appropriate HTTP status codes and a consistent JSON error shape.
- Validate request data before it reaches application logic or the database.

## Relationship to REST

This draft uses REST-style conventions: URLs identify resources, HTTP methods
describe the operation, and assignment updates target an individual assignment.
It is not yet a claim of strict REST compliance. In particular, the Master Plan
proposes server-managed sessions; we should review that choice against REST's
statelessness constraint when we decide the authentication design.

## General conventions

- JSON request and response bodies use `Content-Type: application/json`.
- Authenticated routes require a valid server-managed session.
- Successful resource creation returns `201 Created`.
- Invalid input returns `400 Bad Request`; missing authentication returns
  `401 Unauthorized`; a missing resource returns `404 Not Found`; a duplicate
  unique account name returns `409 Conflict`.
- Errors use this proposed shape:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request could not be validated."
  }
}
```

## Proposed endpoints

| Method and path | Auth | Purpose |
|---|---|---|
| `POST /api/auth/register` | No | Create an account. |
| `POST /api/auth/login` | No | Check credentials and start a server-managed session. |
| `POST /api/auth/logout` | Yes | End the current session. |
| `GET /api/auth/me` | Yes | Return the current user's public account fields. |
| `GET /api/subjects` | Yes | List the current user's subjects. |
| `POST /api/subjects` | Yes | Explicitly create a subject for the current user, independently of assignments. |
| `GET /api/assignments` | Yes | List the current user's assignments; optional filters can be added. |
| `POST /api/assignments` | Yes | Create an assignment belonging to the current user. |
| `PATCH /api/assignments/:assignmentId` | Yes | Update selected fields on an owned assignment, including completion. |
| `DELETE /api/assignments/:assignmentId` | Yes | Delete an owned assignment. |

## Example assignment requests

Create an assignment:

```http
POST /api/assignments
Content-Type: application/json
```

```json
{
  "title": "Read chapter 1",
  "subjectId": "subject-id",
  "dueAt": "2026-12-15",
  "priority": "high"
}
```

Proposed response (`201`):

```json
{
  "assignment": {
    "id": "assignment-id",
    "title": "Read chapter 1",
    "subjectId": "subject-id",
    "dueAt": "2026-12-15",
    "priority": "high",
    "completed": false
  }
}
```

Mark it completed:

```http
PATCH /api/assignments/assignment-id
Content-Type: application/json
```

```json
{
  "completed": true
}
```

The server must verify that the assignment belongs to the authenticated user
before returning or changing it. The client must not choose another user's
identity for this check.

## Open API decisions

- Is email required during registration, or is username sufficient?
- Which subject fields can users edit, and what should happen to linked
  assignments if a subject is deleted?
- Should `dueAt` be a date-only value or a timestamp with a time zone?
- Which assignment fields are required, and should descriptions be supported?
- What session expiration and cookie settings should be used?
- Which filters should `GET /api/assignments` support in the first version?
