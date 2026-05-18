---
topic: "REST API Design and Implementation"
created: "2026-05-05"
tags: ["api", "rest", "backend", "http"]
---

# REST API Guide

REST (Representational State Transfer) is an architectural style for designing networked applications using HTTP. It's the most widely used API style for web services.

## Core Principles

REST APIs are built on several core principles:

- **Client-Server Architecture**: Client and server are independent, improving scalability
- **Statelessness**: Each request contains all information needed; server doesn't store session state
- **Uniform Interface**: Consistent URLs, HTTP methods, and status codes
- **Cacheable**: Responses can be marked cacheable to enhance performance
- **Layered System**: Can operate across multiple layers to support scalability and security

## HTTP Methods & CRUD Operations

REST maps HTTP methods to Create, Read, Update, Delete operations:

| Method | Operation | Use Case | Status Code |
|--------|-----------|----------|-------------|
| GET | Read | Retrieve resource(s) | 200 OK |
| POST | Create | Create new resource | 201 Created |
| PUT | Replace | Update entire resource | 200 OK / 204 No Content |
| PATCH | Update | Partially update resource | 200 OK / 204 No Content |
| DELETE | Delete | Delete resource | 200 OK / 204 No Content |

### Differences: PUT vs PATCH

- **PUT**: Replaces the entire resource. Must send full data. Idempotent.
- **PATCH**: Updates only specified fields. Sends only changes. Not always idempotent.

## REST API Design Patterns

### Resource-Oriented Design
Structure endpoints around resources, not actions:

```
Good:
GET /users           # List users
GET /users/123       # Get user 123
POST /users          # Create user
PUT /users/123       # Update user 123
DELETE /users/123    # Delete user 123

Bad:
GET /getUsers
GET /getUserById?id=123
POST /createUser
GET /updateUser?id=123
```

### Hierarchical Resources
```
GET /users/123/posts           # Get all posts by user 123
GET /users/123/posts/456       # Get specific post
POST /users/123/posts          # Create post for user 123
DELETE /users/123/posts/456    # Delete specific post
```

### Query Parameters
Use query parameters for filtering, sorting, pagination:
```
GET /products?category=electronics&sort=price&limit=10&offset=0
GET /posts?author=john&published=true
```

## HTTP Status Codes

### Success Codes
- **200 OK**: Request succeeded
- **201 Created**: Resource created successfully
- **204 No Content**: Request succeeded, no content to return
- **206 Partial Content**: Partial resource (pagination)

### Client Error Codes
- **400 Bad Request**: Invalid request format/data
- **401 Unauthorized**: Authentication required
- **403 Forbidden**: Authenticated but lacks permission
- **404 Not Found**: Resource not found
- **409 Conflict**: Request conflicts with current state
- **422 Unprocessable Entity**: Request format valid but semantically incorrect

### Server Error Codes
- **500 Internal Server Error**: Server error
- **502 Bad Gateway**: Invalid response from upstream server
- **503 Service Unavailable**: Server temporarily unavailable

## Building a Simple REST API

### Example: Node.js + Express

```javascript
const express = require('express');
const app = express();
app.use(express.json());

let users = [
  { id: 1, name: 'John', email: 'john@example.com' },
  { id: 2, name: 'Jane', email: 'jane@example.com' }
];

// GET all users
app.get('/users', (req, res) => {
  res.json(users);
});

// GET single user
app.get('/users/:id', (req, res) => {
  const user = users.find(u => u.id === parseInt(req.params.id));
  if (!user) return res.status(404).json({ message: 'User not found' });
  res.json(user);
});

// POST create user
app.post('/users', (req, res) => {
  const user = {
    id: users.length + 1,
    name: req.body.name,
    email: req.body.email
  };
  users.push(user);
  res.status(201).json(user);
});

// PUT update user
app.put('/users/:id', (req, res) => {
  const user = users.find(u => u.id === parseInt(req.params.id));
  if (!user) return res.status(404).json({ message: 'User not found' });
  user.name = req.body.name;
  user.email = req.body.email;
  res.json(user);
});

// DELETE user
app.delete('/users/:id', (req, res) => {
  users = users.filter(u => u.id !== parseInt(req.params.id));
  res.status(204).send();
});

app.listen(3000, () => console.log('Server running on port 3000'));
```

## REST API Best Practices

1. **Use Nouns, Not Verbs**: Resources are nouns (users, posts), actions are HTTP methods
2. **Consistent Naming**: Use plural nouns (users, not user)
3. **Versioning**: Include version in URL (/v1/users) or headers
4. **Error Responses**: Return consistent error format with status code and message
5. **Pagination**: Support limit/offset or cursor pagination for large datasets
6. **Filtering & Sorting**: Support query parameters for flexibility
7. **Rate Limiting**: Prevent abuse with request limits
8. **Documentation**: Provide clear API documentation (OpenAPI/Swagger)
9. **HTTPS**: Always use HTTPS for security
10. **CORS**: Handle cross-origin requests appropriately

## Real-World Examples

### Social Media Integration
```
GET /social/facebook/posts
POST /social/twitter/tweet
```

### E-Commerce
```
GET /products?category=electronics
POST /orders
GET /orders/123/status
```

### Weather API
```
GET /weather?location=london
GET /forecast?city=new-york&days=7
```
