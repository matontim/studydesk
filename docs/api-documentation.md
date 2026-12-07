# StudyDesk API Documentation (Current State)

This document describes the Express API currently implemented in `server.js`.
It records current behavior for Phase 1; it is not a specification for the
planned API redesign.

## General behavior

- Requests with JSON bodies should use `Content-Type: application/json`.
- Express parses JSON request bodies with `express.json()`.
- The routes currently return JSON response bodies and generally use HTTP 200
  for both successful and unsuccessful operations.
- User records are read from and written to `users.json`.

## Endpoints

### `POST /register`

Create a user record.

Request body:

```json
{
  "username": "student",
  "password": "example-password"
}
```

Successful response (`200`):

```json
{
  "success": true,
  "message": "Account created!"
}
```

If the username already exists (`200`):

```json
{
  "success": false,
  "message": "Username already taken"
}
```

The current implementation appends `{ username, password }` to `users.json`.

### `POST /login`

Check the supplied username and password against a record in `users.json`.

Request body:

```json
{
  "username": "student",
  "password": "example-password"
}
```

Successful response (`200`):

```json
{
  "success": true,
  "message": "Welcome, student!"
}
```

Unsuccessful response (`200`):

```json
{
  "success": false,
  "message": "Invalid username or password"
}
```

The route returns a success result but does not create a server-side session or
authentication token.

### `GET /assignments/:username`

Read the assignment array stored on the matching user record. Replace
`:username` with the user's username.

If the user exists (`200`):

```json
{
  "success": true,
  "assignments": []
}
```

The `assignments` value is an empty array when the user record has no
`assignments` property.

If the user does not exist (`200`):

```json
{
  "success": false,
  "assignments": []
}
```

### `POST /assignments/:username`

Replace the assignment array on the matching user record. Replace `:username`
with the user's username.

Request body:

```json
{
  "assignments": [
    {
      "name": "Read chapter 1",
      "subject": "Biology",
      "due": "2026-12-15",
      "priority": "high",
      "done": false
    }
  ]
}
```

If the user exists (`200`):

```json
{
  "success": true
}
```

If the user does not exist (`200`):

```json
{
  "success": false
}
```

The current route assigns `req.body.assignments` to the user record and writes
the updated user array back to `users.json`.

### `GET /test`

Return a simple server health message.

Response (`200`):

```json
{
  "message": "Server is running!"
}
```

## Frontend usage observed in Phase 1

The browser currently calls `POST /login` and `POST /register`. It does not
call either assignment endpoint. Assignment creation and updates in the UI use
browser `localStorage` instead.

## Current limitations to address during design

- Responses use HTTP 200 even when an operation fails.
- Request bodies are not validated before use.
- Login does not establish a server-side authenticated session.
- Assignment routes identify a user from the URL and do not check who made the
  request.
- Passwords are stored as plain text in the current JSON file. Hashing is
  intentionally deferred to the later authentication and security work.
- The browser assignment data and server assignment data are separate paths.
