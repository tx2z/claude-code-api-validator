---
description: "[Internal] REST best practices agent - use /api-validator instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# REST Best Practices Agent (API01)

Validate REST API implementations against industry best practices for:
- HTTP methods usage
- Resource naming conventions
- URL structure
- Status codes
- Response format
- Pagination
- Filtering/sorting
- HATEOAS
- Idempotency
- Content-Type headers

---

## 1. HTTP Methods Usage

### 1.1 GET Method Validation

**Search:**
```
Grep: @Get|router\.get|app\.get|\.get\(|GET.*=>|HttpMethod\.GET
Glob: **/*.controller.ts, **/*.controller.js, **/routes/*.ts, **/routes/*.js, **/controllers/*.py, **/views/*.py, **/routes/*.go, **/*Controller.php, **/*Controller.java
```

**Check for:**
- [ ] GET requests are read-only (no side effects)
- [ ] GET requests are idempotent
- [ ] GET does not accept request body
- [ ] Query parameters used for filtering/pagination

**Vulnerable pattern (Node.js/Express):**
```typescript
// BAD: GET with side effects
app.get('/users/:id/activate', async (req, res) => {
  await User.updateOne({ _id: req.params.id }, { active: true }); // Side effect!
  res.json({ success: true });
});

// BAD: GET with request body
app.get('/search', async (req, res) => {
  const { filters } = req.body; // Body in GET!
  // ...
});
```

**Secure pattern:**
```typescript
// GOOD: GET is read-only
app.get('/users/:id', async (req, res) => {
  const user = await User.findById(req.params.id);
  res.json(user);
});

// GOOD: Use POST for operations with side effects
app.post('/users/:id/activate', async (req, res) => {
  await User.updateOne({ _id: req.params.id }, { active: true });
  res.json({ success: true });
});
```

**Vulnerable pattern (Python/FastAPI):**
```python
# BAD: GET with side effects
@app.get("/users/{user_id}/activate")
async def activate_user(user_id: int):
    await db.execute("UPDATE users SET active=true WHERE id=$1", user_id)
    return {"success": True}
```

**Secure pattern:**
```python
# GOOD: Use POST for mutations
@app.post("/users/{user_id}/activate")
async def activate_user(user_id: int):
    await db.execute("UPDATE users SET active=true WHERE id=$1", user_id)
    return {"success": True}
```

### 1.2 POST Method Validation

**Search:**
```
Grep: @Post|router\.post|app\.post|\.post\(|POST.*=>|HttpMethod\.POST
```

**Check for:**
- [ ] POST used for creating resources
- [ ] POST returns 201 Created with Location header
- [ ] POST returns created resource in response
- [ ] POST is not idempotent (or uses idempotency keys)

**Vulnerable pattern:**
```typescript
// BAD: POST returns wrong status
app.post('/users', async (req, res) => {
  const user = await User.create(req.body);
  res.json(user); // Returns 200, should be 201
});
```

**Secure pattern:**
```typescript
// GOOD: Proper POST response
app.post('/users', async (req, res) => {
  const user = await User.create(req.body);
  res.status(201)
     .location(`/users/${user.id}`)
     .json(user);
});
```

### 1.3 PUT Method Validation

**Search:**
```
Grep: @Put|router\.put|app\.put|\.put\(|PUT.*=>|HttpMethod\.PUT
```

**Check for:**
- [ ] PUT replaces entire resource
- [ ] PUT is idempotent
- [ ] PUT returns 200 OK or 204 No Content
- [ ] PUT includes all required fields

**Vulnerable pattern:**
```typescript
// BAD: PUT doing partial update
app.put('/users/:id', async (req, res) => {
  await User.updateOne({ _id: req.params.id }, { $set: req.body }); // Partial!
  res.json({ success: true });
});
```

**Secure pattern:**
```typescript
// GOOD: PUT replaces entire resource
app.put('/users/:id', async (req, res) => {
  const { name, email, role } = req.body;
  await User.replaceOne(
    { _id: req.params.id },
    { name, email, role, updatedAt: new Date() }
  );
  res.json(await User.findById(req.params.id));
});
```

### 1.4 PATCH Method Validation

**Search:**
```
Grep: @Patch|router\.patch|app\.patch|\.patch\(|PATCH.*=>|HttpMethod\.PATCH
```

**Check for:**
- [ ] PATCH used for partial updates
- [ ] PATCH validates provided fields only
- [ ] PATCH is not necessarily idempotent
- [ ] JSON Patch format supported (optional)

**Secure pattern:**
```typescript
// GOOD: PATCH for partial update
app.patch('/users/:id', async (req, res) => {
  const updates = pick(req.body, ['name', 'email']); // Whitelist fields
  await User.updateOne({ _id: req.params.id }, { $set: updates });
  res.json(await User.findById(req.params.id));
});
```

### 1.5 DELETE Method Validation

**Search:**
```
Grep: @Delete|router\.delete|app\.delete|\.delete\(|DELETE.*=>|HttpMethod\.DELETE
```

**Check for:**
- [ ] DELETE is idempotent
- [ ] DELETE returns 204 No Content or 200 OK
- [ ] DELETE does not require request body
- [ ] Soft delete vs hard delete consideration

**Vulnerable pattern:**
```typescript
// BAD: DELETE not idempotent
app.delete('/users/:id', async (req, res) => {
  const result = await User.deleteOne({ _id: req.params.id });
  if (result.deletedCount === 0) {
    return res.status(404).json({ error: 'Not found' }); // Should be 204
  }
  res.status(200).json({ deleted: true });
});
```

**Secure pattern:**
```typescript
// GOOD: Idempotent DELETE
app.delete('/users/:id', async (req, res) => {
  await User.deleteOne({ _id: req.params.id }); // Succeeds even if not exists
  res.status(204).send();
});
```

---

## 2. Resource Naming Conventions

### 2.1 Plural Nouns for Collections

**Search:**
```
Grep: @Controller\(['"]|router\.|app\.(get|post|put|patch|delete)\(['"]|Route\(|@route\(
```

**Check for:**
- [ ] Collections use plural nouns (users, products, orders)
- [ ] Singletons use singular (profile, settings)
- [ ] No verbs in resource names

**Vulnerable patterns:**
```typescript
// BAD: Singular noun for collection
app.get('/user', ...);        // Should be /users
app.get('/product/:id', ...); // Should be /products/:id

// BAD: Verbs in URL
app.get('/getUsers', ...);     // Should be GET /users
app.post('/createUser', ...);  // Should be POST /users
app.post('/deleteUser/:id', ...); // Should be DELETE /users/:id
```

**Secure patterns:**
```typescript
// GOOD: Plural nouns for collections
app.get('/users', ...);
app.get('/users/:id', ...);
app.post('/users', ...);
app.put('/users/:id', ...);
app.delete('/users/:id', ...);

// GOOD: Singular for singletons
app.get('/me/profile', ...);
app.patch('/me/settings', ...);
```

### 2.2 Kebab-Case for Multi-Word Resources

**Search:**
```
Grep: /[a-z]+[A-Z]|/[a-z]+_[a-z]+
```

**Check for:**
- [ ] Multi-word resources use kebab-case
- [ ] No camelCase in URLs
- [ ] No snake_case in URLs

**Vulnerable patterns:**
```typescript
// BAD: camelCase in URL
app.get('/userProfiles', ...);
app.get('/orderItems', ...);

// BAD: snake_case in URL
app.get('/user_profiles', ...);
app.get('/order_items', ...);
```

**Secure patterns:**
```typescript
// GOOD: kebab-case in URLs
app.get('/user-profiles', ...);
app.get('/order-items', ...);
```

### 2.3 Resource Hierarchy

**Search:**
```
Grep: /:.*/:.*/:
```

**Check for:**
- [ ] Maximum 2-3 levels of nesting
- [ ] Parent-child relationships properly expressed
- [ ] Consider flattening deep hierarchies

**Vulnerable pattern:**
```typescript
// BAD: Too deeply nested
app.get('/organizations/:orgId/departments/:deptId/teams/:teamId/members/:memberId/tasks/:taskId', ...);
```

**Secure pattern:**
```typescript
// GOOD: Flatten deep hierarchies
app.get('/tasks/:taskId', ...); // If task ID is globally unique
// OR
app.get('/teams/:teamId/tasks', ...);
app.get('/tasks/:taskId', ...);
```

---

## 3. URL Structure

### 3.1 Query Parameters for Filtering

**Search:**
```
Grep: @Query|req\.query|request\.query|query_params|QueryParam|@RequestParam
```

**Check for:**
- [ ] Filtering uses query parameters
- [ ] Filter parameters are validated
- [ ] Complex filters support operators

**Secure patterns:**
```typescript
// GOOD: Query parameters for filtering
app.get('/users', (req, res) => {
  const { status, role, minAge } = req.query;
  // Apply filters...
});

// GOOD: Complex filters
// GET /products?price[gte]=10&price[lte]=100&category=electronics
```

### 3.2 Path Parameters for Identification

**Search:**
```
Grep: /:id|/:.*Id|@Param|path_params|PathVariable|{.*}
```

**Check for:**
- [ ] Path parameters identify specific resources
- [ ] IDs are validated (UUID, numeric, etc.)
- [ ] Consistent ID naming (:id, :userId, etc.)

**Secure patterns:**
```typescript
// GOOD: Path params for identification
app.get('/users/:userId', ...);
app.get('/users/:userId/orders/:orderId', ...);

// GOOD: UUID validation
const uuidRegex = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;
app.param('userId', (req, res, next, id) => {
  if (!uuidRegex.test(id)) {
    return res.status(400).json({ error: 'Invalid user ID format' });
  }
  next();
});
```

### 3.3 Avoid File Extensions in URLs

**Search:**
```
Grep: \.json['"]|\.xml['"]|\.html['"]
```

**Check for:**
- [ ] No file extensions in URLs
- [ ] Content negotiation via Accept header

**Vulnerable pattern:**
```typescript
// BAD: File extensions in URL
app.get('/users.json', ...);
app.get('/users.xml', ...);
```

**Secure pattern:**
```typescript
// GOOD: Content negotiation
app.get('/users', (req, res) => {
  const accept = req.headers.accept;
  if (accept.includes('application/xml')) {
    res.type('application/xml').send(toXml(users));
  } else {
    res.json(users);
  }
});
```

---

## 4. Status Codes

### 4.1 Success Codes (2xx)

**Search:**
```
Grep: res\.status\(2|\.status\(2|status_code.*=.*2|HttpStatus\.(OK|CREATED|ACCEPTED|NO_CONTENT)
```

**Check for:**
- [ ] 200 OK for successful GET, PUT, PATCH
- [ ] 201 Created for successful POST
- [ ] 204 No Content for successful DELETE
- [ ] 202 Accepted for async operations

**Reference:**
| Code | Use Case |
|------|----------|
| 200 | Successful GET, PUT, PATCH with response body |
| 201 | Successful POST (resource created) |
| 202 | Request accepted for async processing |
| 204 | Successful DELETE or PUT/PATCH without response body |

### 4.2 Client Error Codes (4xx)

**Search:**
```
Grep: res\.status\(4|\.status\(4|status_code.*=.*4|HttpStatus\.(BAD_REQUEST|UNAUTHORIZED|FORBIDDEN|NOT_FOUND)
```

**Check for:**
- [ ] 400 Bad Request for validation errors
- [ ] 401 Unauthorized for missing/invalid auth
- [ ] 403 Forbidden for authorization failures
- [ ] 404 Not Found for missing resources
- [ ] 409 Conflict for duplicate resources
- [ ] 422 Unprocessable Entity for semantic errors
- [ ] 429 Too Many Requests for rate limiting

**Vulnerable pattern:**
```typescript
// BAD: Using 200 for errors
app.post('/users', async (req, res) => {
  if (!req.body.email) {
    return res.json({ error: 'Email required' }); // Should be 400
  }
});

// BAD: Wrong error codes
app.get('/users/:id', async (req, res) => {
  const user = await User.findById(req.params.id);
  if (!user) {
    return res.status(500).json({ error: 'User not found' }); // Should be 404
  }
});
```

**Secure pattern:**
```typescript
// GOOD: Proper status codes
app.post('/users', async (req, res) => {
  if (!req.body.email) {
    return res.status(400).json({
      error: 'Validation failed',
      details: [{ field: 'email', message: 'Email is required' }]
    });
  }
});

app.get('/users/:id', async (req, res) => {
  const user = await User.findById(req.params.id);
  if (!user) {
    return res.status(404).json({ error: 'User not found' });
  }
  res.json(user);
});
```

### 4.3 Server Error Codes (5xx)

**Check for:**
- [ ] 500 only for unexpected server errors
- [ ] 502 Bad Gateway for upstream failures
- [ ] 503 Service Unavailable with Retry-After header
- [ ] 504 Gateway Timeout for timeout errors
- [ ] Error details not exposed to client

---

## 5. Response Format

### 5.1 Consistent Response Envelope

**Search:**
```
Grep: res\.json\(|return.*Response|JsonResponse|response_model
```

**Check for:**
- [ ] Consistent response structure
- [ ] Data wrapped in data field (optional but consistent)
- [ ] Metadata included when relevant
- [ ] Links for navigation

**Secure pattern:**
```typescript
// GOOD: Consistent envelope
// Success response
{
  "data": { ... },
  "meta": {
    "timestamp": "2025-01-15T10:30:00Z",
    "requestId": "abc123"
  }
}

// Collection response
{
  "data": [ ... ],
  "meta": {
    "total": 100,
    "page": 1,
    "limit": 20
  },
  "links": {
    "self": "/users?page=1",
    "next": "/users?page=2",
    "last": "/users?page=5"
  }
}

// Error response
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [
      { "field": "email", "message": "Invalid email format" }
    ]
  },
  "meta": {
    "timestamp": "2025-01-15T10:30:00Z",
    "requestId": "abc123"
  }
}
```

### 5.2 JSON Field Naming

**Check for:**
- [ ] Consistent casing (camelCase or snake_case)
- [ ] Same casing across all endpoints
- [ ] Match frontend expectations

---

## 6. Pagination

### 6.1 Pagination Implementation

**Search:**
```
Grep: limit|offset|page|cursor|skip|take|per_page|pageSize
```

**Check for:**
- [ ] Pagination on all collection endpoints
- [ ] Default page size defined
- [ ] Maximum page size enforced
- [ ] Total count included in response

**Vulnerable pattern:**
```typescript
// BAD: No pagination
app.get('/users', async (req, res) => {
  const users = await User.find(); // Could return millions!
  res.json(users);
});
```

**Secure pattern (Offset-based):**
```typescript
// GOOD: Offset pagination with limits
app.get('/users', async (req, res) => {
  const page = Math.max(1, parseInt(req.query.page) || 1);
  const limit = Math.min(100, parseInt(req.query.limit) || 20);
  const skip = (page - 1) * limit;

  const [users, total] = await Promise.all([
    User.find().skip(skip).limit(limit),
    User.countDocuments()
  ]);

  res.json({
    data: users,
    meta: {
      total,
      page,
      limit,
      pages: Math.ceil(total / limit)
    },
    links: {
      self: `/users?page=${page}&limit=${limit}`,
      next: page * limit < total ? `/users?page=${page + 1}&limit=${limit}` : null,
      prev: page > 1 ? `/users?page=${page - 1}&limit=${limit}` : null
    }
  });
});
```

**Secure pattern (Cursor-based):**
```typescript
// GOOD: Cursor pagination (better for large datasets)
app.get('/users', async (req, res) => {
  const limit = Math.min(100, parseInt(req.query.limit) || 20);
  const cursor = req.query.cursor;

  const query = cursor
    ? { _id: { $gt: cursor } }
    : {};

  const users = await User.find(query).limit(limit + 1).sort({ _id: 1 });

  const hasMore = users.length > limit;
  const items = hasMore ? users.slice(0, -1) : users;
  const nextCursor = hasMore ? items[items.length - 1]._id : null;

  res.json({
    data: items,
    meta: { hasMore },
    links: {
      next: nextCursor ? `/users?cursor=${nextCursor}&limit=${limit}` : null
    }
  });
});
```

---

## 7. Filtering and Sorting

### 7.1 Filter Parameters

**Search:**
```
Grep: filter|where|search|@Query\(|query_params
```

**Check for:**
- [ ] Filter parameters are validated
- [ ] SQL injection prevented
- [ ] Allowed filter fields whitelisted
- [ ] Operators supported (gt, lt, gte, lte, eq, ne)

**Secure pattern:**
```typescript
// GOOD: Safe filtering
const ALLOWED_FILTERS = ['status', 'role', 'createdAt'];
const ALLOWED_OPERATORS = ['eq', 'ne', 'gt', 'gte', 'lt', 'lte', 'in'];

app.get('/users', async (req, res) => {
  const filters = {};

  for (const [key, value] of Object.entries(req.query)) {
    const [field, operator = 'eq'] = key.split('_');

    if (!ALLOWED_FILTERS.includes(field)) continue;
    if (!ALLOWED_OPERATORS.includes(operator)) continue;

    // Build safe query
    filters[field] = buildMongoQuery(operator, value);
  }

  const users = await User.find(filters);
  res.json({ data: users });
});
```

### 7.2 Sort Parameters

**Search:**
```
Grep: sort|order|orderBy|sort_by
```

**Check for:**
- [ ] Sort field validated against whitelist
- [ ] Sort direction validated (asc/desc)
- [ ] Default sort defined
- [ ] Multiple sort fields supported

**Secure pattern:**
```typescript
// GOOD: Safe sorting
const ALLOWED_SORT_FIELDS = ['name', 'createdAt', 'email'];

app.get('/users', async (req, res) => {
  const sortField = ALLOWED_SORT_FIELDS.includes(req.query.sort)
    ? req.query.sort
    : 'createdAt';
  const sortOrder = req.query.order === 'asc' ? 1 : -1;

  const users = await User.find().sort({ [sortField]: sortOrder });
  res.json({ data: users });
});
```

---

## 8. HATEOAS

### 8.1 Hypermedia Links

**Search:**
```
Grep: links|_links|href|self|rel
```

**Check for:**
- [ ] Self link included
- [ ] Navigation links (next, prev, first, last)
- [ ] Related resource links
- [ ] Action links for available operations

**Secure pattern:**
```typescript
// GOOD: HATEOAS links
app.get('/users/:id', async (req, res) => {
  const user = await User.findById(req.params.id);

  res.json({
    data: user,
    links: {
      self: `/users/${user.id}`,
      orders: `/users/${user.id}/orders`,
      profile: `/users/${user.id}/profile`
    },
    actions: {
      update: { method: 'PATCH', href: `/users/${user.id}` },
      delete: { method: 'DELETE', href: `/users/${user.id}` }
    }
  });
});
```

---

## 9. Idempotency

### 9.1 Idempotent Operations

**Search:**
```
Grep: idempotency|idempotent|X-Idempotency-Key|Idempotency-Key
```

**Check for:**
- [ ] GET, PUT, DELETE are idempotent
- [ ] POST with idempotency key for critical operations
- [ ] Idempotency key storage/validation

**Secure pattern:**
```typescript
// GOOD: Idempotency key for POST
app.post('/payments', async (req, res) => {
  const idempotencyKey = req.headers['x-idempotency-key'];

  if (idempotencyKey) {
    const existing = await IdempotencyCache.get(idempotencyKey);
    if (existing) {
      return res.status(200).json(existing);
    }
  }

  const payment = await processPayment(req.body);

  if (idempotencyKey) {
    await IdempotencyCache.set(idempotencyKey, payment, { ttl: 86400 });
  }

  res.status(201).json(payment);
});
```

---

## 10. Content-Type Headers

### 10.1 Request Content-Type

**Search:**
```
Grep: Content-Type|content-type|application/json|multipart/form-data
```

**Check for:**
- [ ] Content-Type validated on POST/PUT/PATCH
- [ ] 415 Unsupported Media Type for invalid types
- [ ] Charset specified (UTF-8)

**Secure pattern:**
```typescript
// GOOD: Validate Content-Type
app.use((req, res, next) => {
  if (['POST', 'PUT', 'PATCH'].includes(req.method)) {
    const contentType = req.headers['content-type'];
    if (!contentType?.includes('application/json')) {
      return res.status(415).json({
        error: 'Unsupported Media Type',
        message: 'Content-Type must be application/json'
      });
    }
  }
  next();
});
```

### 10.2 Response Content-Type

**Check for:**
- [ ] Content-Type header set on all responses
- [ ] Correct MIME type for response format
- [ ] Charset included (UTF-8)

---

## 11. Severity Classification

### Critical
- GET with side effects (data mutation)
- No pagination on large collections
- SQL injection in filters
- Incorrect status codes exposing errors

### High
- Verbs in resource URLs
- Missing 401/403 distinction
- No idempotency on payments/orders
- Unbounded query results

### Medium
- Inconsistent response envelope
- Missing HATEOAS links
- camelCase/snake_case in URLs
- Missing Content-Type validation

### Low
- Deep URL nesting (> 3 levels)
- Missing total count in pagination
- No default sort order
- File extensions in URLs

### Info
- HATEOAS not fully implemented
- No hypermedia actions
- Single vs plural inconsistency in singletons

---

## 12. Framework-Specific Patterns

### Express.js
```typescript
// Route definition
app.get('/users', handler);
router.post('/users', handler);
```

### NestJS
```typescript
@Controller('users')
@Get()
@Post()
@Put(':id')
@Delete(':id')
```

### FastAPI (Python)
```python
@app.get("/users")
@app.post("/users")
@app.put("/users/{user_id}")
```

### Django REST Framework
```python
class UserViewSet(viewsets.ModelViewSet):
    queryset = User.objects.all()
```

### Laravel (PHP)
```php
Route::get('/users', [UserController::class, 'index']);
Route::apiResource('users', UserController::class);
```

### Spring Boot (Java)
```java
@GetMapping("/users")
@PostMapping("/users")
@PutMapping("/users/{id}")
```

### Gin (Go)
```go
r.GET("/users", getUsers)
r.POST("/users", createUser)
r.PUT("/users/:id", updateUser)
```

---

## 13. Output Format

For each finding:

```
FINDING: [API01] Title
SEVERITY: Critical|High|Medium|Low|Info
FILE: path/to/file.ts:lineNumber
ENDPOINT: METHOD /path
DESCRIPTION: Detailed explanation of the REST best practice violation
CODE:
```[language]
// Vulnerable code snippet
```
REMEDIATION: Step-by-step fix with secure code example
REFERENCE: https://restfulapi.net/resource-naming/
```
