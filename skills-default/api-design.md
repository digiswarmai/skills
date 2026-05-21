# Skill: API Design

## REST Conventions

Use standard HTTP methods correctly:

| Method | Use for | Idempotent |
|--------|---------|-----------|
| GET | Read — never mutates state | Yes |
| POST | Create a new resource | No |
| PUT | Replace a resource entirely | Yes |
| PATCH | Partial update | No |
| DELETE | Remove a resource | Yes |

---

## URL Structure

```
/api/v1/{resource}            ← collection
/api/v1/{resource}/{id}       ← single item
/api/v1/{resource}/{id}/{sub} ← sub-resource
```

Rules:
- Lowercase, hyphen-separated: `/user-profiles` not `/userProfiles`
- Nouns, not verbs: `/orders` not `/getOrders`
- Plural for collections: `/users` not `/user`
- Always version the API: `/api/v1/` — never unversioned public endpoints

---

## Request and Response Format

All APIs use JSON. Always set `Content-Type: application/json`.

**Success response:**
```json
{
  "data": { ... },
  "meta": { "page": 1, "total": 42 }
}
```

**Error response:**
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Email is required",
    "field": "email"
  }
}
```

Use consistent error codes as string constants, not raw HTTP status messages.

---

## HTTP Status Codes

| Code | When to use |
|------|------------|
| 200 | Success with body |
| 201 | Resource created |
| 204 | Success, no body |
| 400 | Client error — bad input |
| 401 | Not authenticated |
| 403 | Authenticated but not authorised |
| 404 | Resource not found |
| 409 | Conflict — e.g. duplicate unique field |
| 422 | Validation error |
| 429 | Rate limit exceeded |
| 500 | Unexpected server error |

Never return 200 with an error body. Never return 500 for a client mistake.

---

## Pagination

All list endpoints must support pagination. Default page size: 20. Maximum: 100.

```
GET /api/v1/users?page=2&limit=20
```

Response includes:
```json
{
  "data": [...],
  "meta": {
    "page": 2,
    "limit": 20,
    "total": 153,
    "totalPages": 8
  }
}
```

---

## Versioning

- Increment the version (`v2`) when making a breaking change
- A breaking change is: removing a field, changing a field type, changing behaviour of an existing endpoint
- Adding new optional fields or new endpoints is non-breaking — no version bump needed
- Maintain the previous version for at least one release cycle before deprecating

---

## Documentation

Every new endpoint must be documented. At minimum, add a comment block above the route handler:
```js
/**
 * GET /api/v1/users/:id
 * Returns a single user by ID.
 * Auth required: yes (Bearer token)
 * Params: id (string, UUID)
 * Returns: 200 { data: User } | 404 | 401
 */
```
