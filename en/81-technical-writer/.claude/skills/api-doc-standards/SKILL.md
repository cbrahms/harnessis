---
name: api-doc-standards
description: "API documentation standards and pattern library. The standard the doc-writer agent references when writing REST/GraphQL/gRPC API documentation. Use for requests such as 'API documentation standards' or 'write an API reference'. Note: auto-generating OpenAPI specs and running API tests are out of scope."
---

# API Doc Standards — API Documentation Standards

Specifications and patterns that standardize the quality of the doc-writer agent's API documentation.

## Required Sections for REST API Docs

```
1. Overview — API purpose, target users, base URL
2. Authentication — auth method, obtaining/refreshing tokens
3. Common conventions — request/response format, pagination, error codes
4. Endpoint reference — CRUD per resource
5. Error handling — error code table, troubleshooting
6. Changelog — changes per version
```

## Endpoint Documentation Template

```markdown
## POST /api/v1/users

Creates a user.

### Request

**Headers**
| Header | Value | Required |
|--------|-------|----------|
| Authorization | Bearer {token} | Yes |
| Content-Type | application/json | Yes |

**Body**
| Field | Type | Required | Description | Constraints |
|-------|------|----------|-------------|-------------|
| email | string | Yes | Email | RFC 5322, 254 chars |
| name | string | Yes | Name | 2–50 chars |
| role | string | No | Role | admin/user/viewer, default: user |

### Response

**Success (201 Created)**
{ "id": "usr_abc123", "email": "...", "name": "..." }

**Errors**
| Status | Code | Description |
|--------|------|-------------|
| 400 | INVALID_EMAIL | Invalid email format |
| 409 | DUPLICATE_EMAIL | Email already exists |
| 422 | VALIDATION_ERROR | Validation error |
```

## Standard Error Response Format

```json
{
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "The requested resource could not be found.",
    "details": [{ "field": "user_id", "reason": "does not exist" }],
    "request_id": "req_xyz789"
  }
}
```

## HTTP Status Code Mapping

| Range | Meaning | Codes Used |
|-------|---------|-----------|
| 2xx | Success | 200, 201, 204 |
| 4xx | Client error | 400, 401, 403, 404, 409, 422, 429 |
| 5xx | Server error | 500, 502, 503 |

## Pagination Documentation Standard

### Cursor-Based (recommended)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| limit | integer | 20 | Number of items (1–100) |
| cursor | string | - | Cursor for the next page |

Response metadata: `has_more`, `next_cursor`

### Offset-Based

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | integer | 1 | Page number |
| per_page | integer | 20 | Number of items |
| sort | string | created_at | Sort field |
| order | string | desc | Sort direction |

## Authentication Section Standard

```markdown
## Authentication
All API requests require a Bearer token.

### Obtain a token: POST /auth/token
### Use the token: Authorization: Bearer {access_token}
### Refresh the token: POST /auth/refresh (when expired)

| Status Code | Cause | Action |
|-------------|-------|--------|
| 401 | Token missing/expired | Reissue |
| 403 | Insufficient permissions | Check role |
```

## Rate Limiting Documentation Standard

| Plan | Limit | Unit |
|------|-------|------|
| Free | 100 | Per minute |
| Pro | 1,000 | Per minute |
| Enterprise | 10,000 | Per minute |

Response headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`
When exceeded: 429 + `Retry-After` header

## Versioning Documentation Standard

- URL path versioning: `/api/v1/`, `/api/v2/`
- Backward compatible: adding new fields/endpoints/optional parameters
- Breaking: removing fields, changing structure, adding required parameters → requires a new version
- Deprecation notice: at least 6 months in advance

## Documentation Quality Checklist

| Item | Standard |
|------|---------|
| Examples | Request + response + error for every endpoint |
| Types | string, integer, boolean, array, object |
| Required/optional | Marked on every parameter |
| Constraints | Length, allowed values, patterns |
| Auth | Required permissions per endpoint |
| SDK examples | cURL + at least one language |
| Changelog | Date + change + scope of impact |
