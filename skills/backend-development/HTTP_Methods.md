---
topic: "HTTP Methods and Status Codes"
created: "2026-05-05"
tags: ["http", "protocol", "web", "methods", "status-codes"]
---

# HTTP Methods and Status Codes

HTTP (HyperText Transfer Protocol) is the foundation of web communication. Understanding HTTP methods and status codes is crucial for API development.

## HTTP Methods

HTTP defines several methods (verbs) for different operations on resources:

### GET - Retrieve Data

Retrieves data without modifying it. Safe and idempotent.

```
GET /users
GET /users/123
GET /users?role=admin&limit=10
```

**Characteristics**:
- Safe (doesn't change server state)
- Idempotent (multiple requests have same effect)
- No request body
- Can be cached
- Should return 200 OK on success

**Response Example**:
```json
{
  "id": 123,
  "name": "John Doe",
  "email": "john@example.com"
}
```

### POST - Create Data

Creates new resources. Not safe, not idempotent.

```
POST /users
Content-Type: application/json

{
  "name": "Jane Doe",
  "email": "jane@example.com"
}
```

**Characteristics**:
- Not safe (changes server state)
- Not idempotent (multiple requests create multiple resources)
- Has request body
- Not cacheable
- Should return 201 Created on success

**Response Example**:
```json
{
  "id": 124,
  "name": "Jane Doe",
  "email": "jane@example.com"
}
```

### PUT - Replace Data

Replaces entire resource. Should send complete resource.

```
PUT /users/123
Content-Type: application/json

{
  "name": "John Smith",
  "email": "john.smith@example.com"
}
```

**Characteristics**:
- Safe from original issue perspective but changes data
- Idempotent (same request always results in same state)
- Requires complete resource in body
- Should return 200 OK or 204 No Content

### PATCH - Partially Update

Updates specific fields of a resource.

```
PATCH /users/123
Content-Type: application/json

{
  "email": "newemail@example.com"
}
```

**Characteristics**:
- Changes server state
- Not always idempotent
- Partial data in body
- Should return 200 OK or 204 No Content

### DELETE - Remove Data

Removes a resource. Should be idempotent.

```
DELETE /users/123
```

**Characteristics**:
- Changes server state
- Idempotent (deleting already deleted resource still succeeds)
- No request body
- Should return 204 No Content or 200 OK

### HEAD - Like GET But No Body

Identical to GET but server doesn't return message body.

```
HEAD /users
```

**Uses**:
- Check if resource exists
- Get metadata without downloading body
- Check last-modified date

### OPTIONS - Describe Communication

Returns allowed methods and headers for a resource.

```
OPTIONS /users
```

**Response Headers**:
```
Allow: GET, POST, PUT, DELETE
```

**Uses**:
- CORS preflight requests
- Discover available methods
- Check API capabilities

## PUT vs PATCH

| Aspect | PUT | PATCH |
|--------|-----|-------|
| Update Type | Full replacement | Partial update |
| Request Body | Complete resource | Only changed fields |
| Idempotence | Yes | Not always |
| Use Case | Replace entire object | Update specific fields |

**PUT Example**:
```
PUT /users/123
{
  "name": "John",
  "email": "john@example.com",
  "age": 30
}
// Replaces entire user, all fields required
```

**PATCH Example**:
```
PATCH /users/123
{
  "email": "newemail@example.com"
}
// Updates only email, other fields unchanged
```

## HTTP Status Codes

Status codes indicate the result of HTTP requests:

### 1xx - Informational

**100 Continue**: Initial request OK, client should continue

```
GET /large-file HTTP/1.1
Expect: 100-continue

HTTP/1.1 100 Continue
```

**101 Switching Protocols**: Upgrading connection (HTTP to WebSocket)

### 2xx - Success

**200 OK**: Request succeeded, return response body

```
GET /users/123
HTTP/1.1 200 OK

{"id": 123, "name": "John"}
```

**201 Created**: Resource created successfully

```
POST /users
HTTP/1.1 201 Created
Location: /users/124

{"id": 124, "name": "Jane"}
```

**202 Accepted**: Request accepted for processing (async)

```
POST /reports/generate
HTTP/1.1 202 Accepted

{"job_id": "job-123"}
```

**204 No Content**: Success but no response body

```
DELETE /users/123
HTTP/1.1 204 No Content
```

**206 Partial Content**: Partial resource (pagination/range requests)

```
GET /file.zip
Range: bytes=0-1023
HTTP/1.1 206 Partial Content
```

### 3xx - Redirection

**300 Multiple Choices**: Multiple representations available

```
GET /document
HTTP/1.1 300 Multiple Choices

Choose: /document.html, /document.pdf
```

**301 Moved Permanently**: Resource moved permanently

```
GET /oldpath
HTTP/1.1 301 Moved Permanently
Location: /newpath
```

**302 Found**: Temporary redirect

```
GET /users/123
HTTP/1.1 302 Found
Location: /users/456
```

**304 Not Modified**: Resource hasn't changed (caching)

```
GET /api/data
If-None-Match: "abc123"
HTTP/1.1 304 Not Modified
```

### 4xx - Client Error

**400 Bad Request**: Malformed request

```
POST /users
{"invalid": "data"}

HTTP/1.1 400 Bad Request
{"error": "Missing required field: name"}
```

**401 Unauthorized**: Authentication required

```
GET /admin
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer realm="api"
```

**403 Forbidden**: Authenticated but no permission

```
GET /admin/users
HTTP/1.1 403 Forbidden
{"error": "Access denied"}
```

**404 Not Found**: Resource doesn't exist

```
GET /users/99999
HTTP/1.1 404 Not Found
{"error": "User not found"}
```

**409 Conflict**: Request conflicts with current state

```
PUT /users/123
{"version": 1}

HTTP/1.1 409 Conflict
{"error": "Resource has been modified"}
```

**422 Unprocessable Entity**: Valid format but semantically incorrect

```
POST /users
{"email": "invalid-email"}

HTTP/1.1 422 Unprocessable Entity
{"error": "Invalid email format"}
```

**429 Too Many Requests**: Rate limit exceeded

```
GET /api/data
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

### 5xx - Server Error

**500 Internal Server Error**: Server error

```
POST /process
HTTP/1.1 500 Internal Server Error
{"error": "An unexpected error occurred"}
```

**502 Bad Gateway**: Invalid response from upstream

```
GET /api/external
HTTP/1.1 502 Bad Gateway
{"error": "Service temporarily unavailable"}
```

**503 Service Unavailable**: Server temporarily unavailable

```
GET /api/data
HTTP/1.1 503 Service Unavailable
Retry-After: 120
```

**504 Gateway Timeout**: Upstream timeout

```
GET /api/slow-service
HTTP/1.1 504 Gateway Timeout
```

## Status Code Grouping by Operation

### GET
- **Success**: 200 OK, 206 Partial Content
- **Client Error**: 400, 401, 403, 404
- **Server Error**: 500, 502, 503

### POST
- **Success**: 201 Created, 202 Accepted
- **Client Error**: 400, 401, 403, 409, 422
- **Server Error**: 500, 502, 503

### PUT
- **Success**: 200 OK, 204 No Content
- **Client Error**: 400, 401, 403, 404, 409, 422
- **Server Error**: 500, 502, 503

### PATCH
- **Success**: 200 OK, 204 No Content
- **Client Error**: 400, 401, 403, 404, 422
- **Server Error**: 500, 502, 503

### DELETE
- **Success**: 204 No Content, 200 OK
- **Client Error**: 401, 403, 404
- **Server Error**: 500, 502, 503

## Best Practices

1. **Use correct methods**: PUT for full update, PATCH for partial
2. **Return appropriate status codes**: Not everything is 200 OK
3. **Include Location header**: For 201 Created responses
4. **Consistent error format**: Always return errors in same format
5. **Use 3xx for redirects**: Don't return content with redirect
6. **Idempotent operations**: GET, PUT, DELETE should be safe to repeat
7. **No side effects on GET**: GET should only retrieve, not modify
8. **Document status codes**: Specify what your API returns
9. **Handle rate limiting**: Return 429 and Retry-After header
10. **Cache appropriately**: Use ETag and Last-Modified headers
