---
description: "[Internal] API consistency agent - use /api-validator instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# API Consistency Agent (API06)

Validate API consistency patterns for:
- Naming patterns across endpoints
- Request/response structure
- Error format consistency
- Date/time formats
- Null handling
- Empty array/object handling
- Enum usage
- Field naming (camelCase, snake_case)

---

## 1. Naming Patterns

### 1.1 Field Naming Convention

**Search:**
```
Grep: \"[a-z]+[A-Z]|\"[a-z]+_[a-z]+|'[a-z]+[A-Z]|'[a-z]+_[a-z]+
Glob: **/*.controller.ts, **/*.dto.ts, **/*.entity.ts, **/models/*.py, **/*.schema.ts
```

**Check for:**
- [ ] Consistent casing across all endpoints
- [ ] Same field named the same everywhere
- [ ] API matches frontend expectations

**Vulnerable pattern:**
```typescript
// BAD: Inconsistent casing
// Endpoint 1
{
  "user_id": "123",
  "firstName": "John",
  "last_name": "Doe"
}

// Endpoint 2
{
  "userId": "123",
  "first_name": "John",
  "lastName": "Doe"
}
```

**Secure pattern (camelCase):**
```typescript
// GOOD: Consistent camelCase everywhere
// Endpoint 1
{
  "userId": "123",
  "firstName": "John",
  "lastName": "Doe"
}

// Endpoint 2
{
  "userId": "123",
  "firstName": "John",
  "lastName": "Doe"
}
```

**Secure pattern (snake_case):**
```typescript
// GOOD: Consistent snake_case everywhere
{
  "user_id": "123",
  "first_name": "John",
  "last_name": "Doe"
}
```

### 1.2 Resource Naming

**Search:**
```
Grep: @Controller|@Get|@Post|app\.(get|post|put|patch|delete)|Route\(
```

**Check for:**
- [ ] Plural nouns for collections (/users, /orders)
- [ ] Consistent path structure
- [ ] No mixed naming styles
- [ ] Action resources consistent (if used)

**Vulnerable pattern:**
```typescript
// BAD: Inconsistent resource naming
app.get('/users', ...);          // Plural
app.get('/order/:id', ...);      // Singular - inconsistent!
app.get('/product-catalog', ...); // Kebab-case
app.get('/userProfile', ...);     // camelCase - inconsistent!
```

**Secure pattern:**
```typescript
// GOOD: Consistent resource naming
app.get('/users', ...);
app.get('/orders/:id', ...);
app.get('/products', ...);
app.get('/user-profiles', ...);
```

### 1.3 Query Parameter Naming

**Search:**
```
Grep: @Query|req\.query|\?.*=|query_params
```

**Check for:**
- [ ] Consistent parameter naming
- [ ] Standard pagination params (page, limit, offset)
- [ ] Standard filter patterns
- [ ] Standard sort patterns

**Vulnerable pattern:**
```typescript
// BAD: Inconsistent query parameters
// Endpoint 1: ?page=1&limit=20
// Endpoint 2: ?pageNum=1&pageSize=20
// Endpoint 3: ?p=1&l=20
```

**Secure pattern:**
```typescript
// GOOD: Standardized query parameters
// All endpoints use:
// ?page=1&limit=20
// ?sort=createdAt&order=desc
// ?filter[status]=active&filter[type]=premium
```

---

## 2. Request/Response Structure

### 2.1 Response Envelope

**Search:**
```
Grep: res\.json|return.*\{|JsonResponse|Response\(
```

**Check for:**
- [ ] Consistent envelope structure
- [ ] Same wrapper for all responses
- [ ] Metadata in consistent location
- [ ] Links in consistent location

**Vulnerable pattern:**
```typescript
// BAD: Inconsistent response structures

// Endpoint 1: Raw data
{ "id": "1", "name": "Product" }

// Endpoint 2: Wrapped in data
{ "data": { "id": "1", "name": "Product" } }

// Endpoint 3: Different wrapper
{ "result": { "id": "1", "name": "Product" }, "success": true }

// Endpoint 4: Array with metadata mixed
{ "items": [...], "total": 100, "page": 1 }
```

**Secure pattern:**
```typescript
// GOOD: Consistent envelope
// Single resource
{
  "data": {
    "id": "1",
    "name": "Product"
  },
  "meta": {
    "timestamp": "2025-01-15T10:30:00Z"
  }
}

// Collection
{
  "data": [
    { "id": "1", "name": "Product 1" },
    { "id": "2", "name": "Product 2" }
  ],
  "meta": {
    "total": 100,
    "page": 1,
    "limit": 20,
    "totalPages": 5
  },
  "links": {
    "self": "/products?page=1",
    "next": "/products?page=2",
    "prev": null
  }
}
```

### 2.2 Request Body Structure

**Search:**
```
Grep: @Body|req\.body|request\.body
```

**Check for:**
- [ ] Consistent request format
- [ ] Same field names as response
- [ ] Nested objects consistent

**Secure pattern:**
```typescript
// GOOD: Request matches response structure

// Create request
{
  "email": "user@example.com",
  "firstName": "John",
  "lastName": "Doe"
}

// Response includes same fields
{
  "data": {
    "id": "123",
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "createdAt": "2025-01-15T10:30:00Z"
  }
}
```

### 2.3 Relationship Structure

**Search:**
```
Grep: relations|include|expand|embed|\$ref
```

**Check for:**
- [ ] Consistent relationship embedding
- [ ] Consistent reference format
- [ ] Clear nested vs linked pattern

**Vulnerable pattern:**
```typescript
// BAD: Inconsistent relationship patterns

// Endpoint 1: Embedded
{ "order": { "id": "1", "items": [{ "id": "1", "product": {...} }] } }

// Endpoint 2: References
{ "order": { "id": "1", "itemIds": ["1", "2"] } }

// Endpoint 3: Mixed
{ "order": { "id": "1", "items": [...], "userId": "123" } }
```

**Secure pattern:**
```typescript
// GOOD: Consistent relationship pattern

// Default: References with optional embedding
{
  "data": {
    "id": "1",
    "userId": "123",
    "itemIds": ["item1", "item2"]
  }
}

// With include=user,items
{
  "data": {
    "id": "1",
    "userId": "123",
    "user": { "id": "123", "name": "John" },
    "itemIds": ["item1", "item2"],
    "items": [
      { "id": "item1", "name": "Product 1" },
      { "id": "item2", "name": "Product 2" }
    ]
  }
}
```

---

## 3. Error Format Consistency

### 3.1 Error Response Structure

**Search:**
```
Grep: error|Error|exception|catch|throw|status\(4|status\(5
```

**Check for:**
- [ ] Same error format everywhere
- [ ] Consistent error fields
- [ ] Machine-readable error codes
- [ ] Human-readable messages

**Vulnerable pattern:**
```typescript
// BAD: Inconsistent error formats

// Endpoint 1
{ "error": "Not found" }

// Endpoint 2
{ "message": "User not found", "code": 404 }

// Endpoint 3
{ "errors": [{ "msg": "Invalid email" }] }

// Endpoint 4
{ "success": false, "error": { "type": "ValidationError", "details": "..." } }
```

**Secure pattern:**
```typescript
// GOOD: Consistent error format

// Single error
{
  "error": {
    "code": "NOT_FOUND",
    "message": "User not found",
    "details": null
  },
  "meta": {
    "timestamp": "2025-01-15T10:30:00Z",
    "requestId": "req_abc123"
  }
}

// Validation errors
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [
      {
        "field": "email",
        "code": "INVALID_FORMAT",
        "message": "Invalid email format"
      },
      {
        "field": "password",
        "code": "TOO_SHORT",
        "message": "Password must be at least 8 characters"
      }
    ]
  },
  "meta": {
    "timestamp": "2025-01-15T10:30:00Z",
    "requestId": "req_abc123"
  }
}
```

### 3.2 Error Codes

**Search:**
```
Grep: code.*:|errorCode|error_code|ErrorCode
```

**Check for:**
- [ ] Consistent error code format
- [ ] Documented error codes
- [ ] Hierarchical codes (if applicable)
- [ ] No magic numbers

**Secure pattern:**
```typescript
// GOOD: Consistent error codes
enum ErrorCode {
  // Authentication errors
  UNAUTHORIZED = 'UNAUTHORIZED',
  TOKEN_EXPIRED = 'TOKEN_EXPIRED',
  INVALID_CREDENTIALS = 'INVALID_CREDENTIALS',

  // Authorization errors
  FORBIDDEN = 'FORBIDDEN',
  INSUFFICIENT_PERMISSIONS = 'INSUFFICIENT_PERMISSIONS',

  // Resource errors
  NOT_FOUND = 'NOT_FOUND',
  ALREADY_EXISTS = 'ALREADY_EXISTS',
  CONFLICT = 'CONFLICT',

  // Validation errors
  VALIDATION_ERROR = 'VALIDATION_ERROR',
  INVALID_FORMAT = 'INVALID_FORMAT',
  REQUIRED_FIELD = 'REQUIRED_FIELD',

  // Server errors
  INTERNAL_ERROR = 'INTERNAL_ERROR',
  SERVICE_UNAVAILABLE = 'SERVICE_UNAVAILABLE',
}
```

---

## 4. Date/Time Formats

### 4.1 Date Format Consistency

**Search:**
```
Grep: Date|date|createdAt|updatedAt|timestamp|ISO|toISOString|format.*date
```

**Check for:**
- [ ] ISO 8601 format everywhere
- [ ] Consistent timezone handling (UTC preferred)
- [ ] Same format for all date fields
- [ ] Timezone included in timestamps

**Vulnerable pattern:**
```typescript
// BAD: Inconsistent date formats
{
  "createdAt": "2025-01-15T10:30:00Z",      // ISO 8601
  "updatedAt": "01/15/2025",                 // US format
  "scheduledFor": "15-01-2025 10:30:00",    // Custom format
  "expiresAt": 1736937000                    // Unix timestamp
}
```

**Secure pattern:**
```typescript
// GOOD: Consistent ISO 8601 with timezone
{
  "createdAt": "2025-01-15T10:30:00Z",
  "updatedAt": "2025-01-15T14:45:30Z",
  "scheduledFor": "2025-01-20T09:00:00Z",
  "expiresAt": "2025-02-15T23:59:59Z"
}

// Or with offset for local times
{
  "localTime": "2025-01-15T10:30:00+05:30"
}
```

### 4.2 Duration Format

**Search:**
```
Grep: duration|interval|period|timeout|ttl
```

**Check for:**
- [ ] Consistent duration format
- [ ] Clear units (seconds, milliseconds)
- [ ] ISO 8601 duration or numeric with unit

**Secure pattern:**
```typescript
// GOOD: Consistent duration format

// Option 1: ISO 8601 duration
{
  "duration": "PT1H30M",  // 1 hour 30 minutes
  "timeout": "PT30S"       // 30 seconds
}

// Option 2: Numeric with explicit unit in field name
{
  "durationMinutes": 90,
  "timeoutSeconds": 30,
  "ttlMs": 3600000
}

// Option 3: Object format
{
  "duration": {
    "value": 90,
    "unit": "minutes"
  }
}
```

---

## 5. Null Handling

### 5.1 Null vs Undefined vs Empty

**Search:**
```
Grep: null|undefined|omit|exclude|\?\:|optional
```

**Check for:**
- [ ] Consistent null representation
- [ ] Clear null vs missing distinction
- [ ] Documented null behavior

**Vulnerable pattern:**
```typescript
// BAD: Inconsistent null handling

// Endpoint 1: Null values included
{ "firstName": "John", "middleName": null, "lastName": "Doe" }

// Endpoint 2: Null values omitted
{ "firstName": "John", "lastName": "Doe" }

// Endpoint 3: Empty string for missing
{ "firstName": "John", "middleName": "", "lastName": "Doe" }
```

**Secure pattern:**
```typescript
// GOOD: Consistent null handling

// Option 1: Always include, use null for missing
{
  "firstName": "John",
  "middleName": null,
  "lastName": "Doe"
}

// Option 2: Omit null/undefined (document this)
{
  "firstName": "John",
  "lastName": "Doe"
  // middleName omitted because it's null
}

// Implementation
class UserResponseDto {
  @Expose()
  firstName: string;

  @Expose()
  @Transform(({ value }) => value ?? null) // Consistent null
  middleName: string | null;

  @Expose()
  lastName: string;
}
```

### 5.2 Nullable Fields Documentation

**Check for:**
- [ ] Nullable fields documented in schema
- [ ] Consistent nullable pattern in DTOs
- [ ] Clear API documentation

---

## 6. Empty Array/Object Handling

### 6.1 Empty Collections

**Search:**
```
Grep: \[\]|\{\}|empty|length.*0
```

**Check for:**
- [ ] Empty arrays returned as [] not null
- [ ] Consistent empty object handling
- [ ] No undefined for empty collections

**Vulnerable pattern:**
```typescript
// BAD: Inconsistent empty handling

// Endpoint 1: Empty array
{ "items": [] }

// Endpoint 2: Null for empty
{ "items": null }

// Endpoint 3: Omitted if empty
{ /* items not present */ }

// Endpoint 4: Empty object when no items
{ "items": {} }
```

**Secure pattern:**
```typescript
// GOOD: Consistent empty handling

// Empty arrays stay as arrays
{
  "data": {
    "id": "1",
    "items": [],        // Empty array, not null
    "tags": [],         // Empty array, not omitted
    "metadata": {}      // Empty object for map-like data
  }
}

// Implementation
class OrderResponseDto {
  @Expose()
  id: string;

  @Expose()
  @Transform(({ value }) => value ?? [])
  items: OrderItemDto[];

  @Expose()
  @Transform(({ value }) => value ?? {})
  metadata: Record<string, any>;
}
```

---

## 7. Enum Usage

### 7.1 Enum Values

**Search:**
```
Grep: enum|status|type|state|category|role
```

**Check for:**
- [ ] Enums used instead of magic strings
- [ ] Consistent enum format (UPPER_CASE or lower_case)
- [ ] Same enum values everywhere
- [ ] Documented enum values

**Vulnerable pattern:**
```typescript
// BAD: Inconsistent enum usage

// Endpoint 1
{ "status": "ACTIVE" }

// Endpoint 2
{ "status": "active" }

// Endpoint 3
{ "status": 1 }  // Magic number!

// Endpoint 4
{ "userStatus": "Active" }  // Different casing
```

**Secure pattern:**
```typescript
// GOOD: Consistent enum values

// Option 1: SCREAMING_SNAKE_CASE
enum OrderStatus {
  PENDING = 'PENDING',
  PROCESSING = 'PROCESSING',
  SHIPPED = 'SHIPPED',
  DELIVERED = 'DELIVERED',
  CANCELLED = 'CANCELLED',
}

// Response
{
  "id": "1",
  "status": "PENDING"
}

// Option 2: lowercase (more REST-friendly)
enum OrderStatus {
  Pending = 'pending',
  Processing = 'processing',
  Shipped = 'shipped',
  Delivered = 'delivered',
  Cancelled = 'cancelled',
}

// Response
{
  "id": "1",
  "status": "pending"
}
```

### 7.2 Enum in Multiple Contexts

**Check for:**
- [ ] Same enum used in request and response
- [ ] Filter by enum uses same values
- [ ] Error messages reference valid values

**Secure pattern:**
```typescript
// GOOD: Enum used consistently

// In response
{ "status": "pending" }

// In request (update)
{ "status": "shipped" }

// In query (filter)
// GET /orders?status=pending,processing

// In error
{
  "error": {
    "code": "INVALID_ENUM_VALUE",
    "message": "Invalid status value",
    "details": {
      "field": "status",
      "value": "invalid",
      "allowedValues": ["pending", "processing", "shipped", "delivered", "cancelled"]
    }
  }
}
```

---

## 8. ID Format Consistency

### 8.1 ID Types

**Search:**
```
Grep: id|Id|ID|uuid|objectId|_id
```

**Check for:**
- [ ] Consistent ID format across resources
- [ ] Same ID type (UUID, numeric, ObjectId)
- [ ] IDs always strings in JSON
- [ ] Consistent ID field naming

**Vulnerable pattern:**
```typescript
// BAD: Inconsistent ID formats

// Endpoint 1: UUID
{ "id": "123e4567-e89b-12d3-a456-426614174000" }

// Endpoint 2: Numeric
{ "id": 12345 }

// Endpoint 3: ObjectId
{ "_id": "507f1f77bcf86cd799439011" }

// Endpoint 4: Custom prefix
{ "id": "usr_123abc" }
```

**Secure pattern:**
```typescript
// GOOD: Consistent ID format

// Option 1: UUID everywhere
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "userId": "987fcdeb-51a2-3bc4-d567-890123456789",
  "orderId": "456e7890-f12a-3b4c-d567-890123456789"
}

// Option 2: Prefixed IDs (Stripe-style)
{
  "id": "ord_123abc456def",
  "userId": "usr_789xyz012abc",
  "productId": "prd_456def789xyz"
}

// Always string, never number
{
  "id": "12345",  // String, not number
  "amount": 99.99 // Numbers for numeric values
}
```

---

## 9. Boolean Field Naming

### 9.1 Boolean Conventions

**Search:**
```
Grep: is[A-Z]|has[A-Z]|can[A-Z]|should[A-Z]|:.*boolean|:.*bool
```

**Check for:**
- [ ] Boolean fields prefixed (is, has, can, should)
- [ ] Consistent prefix usage
- [ ] Clear true/false meaning

**Vulnerable pattern:**
```typescript
// BAD: Unclear boolean naming
{
  "active": true,           // Is it active? Can it be active?
  "email_verified": true,   // Mixed naming style
  "premium": false,         // Unclear what it means
  "deleted": true           // Negatives are confusing
}
```

**Secure pattern:**
```typescript
// GOOD: Clear boolean naming
{
  "isActive": true,
  "isEmailVerified": true,
  "isPremium": false,
  "isDeleted": true,         // Or use soft-delete field
  "hasOrders": true,
  "canEdit": true,
  "shouldNotify": false
}
```

---

## 10. Pagination Consistency

### 10.1 Pagination Parameters

**Search:**
```
Grep: page|limit|offset|cursor|skip|take|per_page
```

**Check for:**
- [ ] Same pagination params everywhere
- [ ] Consistent response metadata
- [ ] Consistent link format

**Vulnerable pattern:**
```typescript
// BAD: Inconsistent pagination

// Endpoint 1
{ "items": [...], "page": 1, "perPage": 20, "total": 100 }

// Endpoint 2
{ "data": [...], "pagination": { "current": 1, "size": 20, "count": 100 } }

// Endpoint 3
{ "results": [...], "offset": 0, "limit": 20, "totalCount": 100 }
```

**Secure pattern:**
```typescript
// GOOD: Consistent pagination

// All endpoints
{
  "data": [...],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "totalPages": 5
  },
  "links": {
    "self": "/users?page=1&limit=20",
    "first": "/users?page=1&limit=20",
    "prev": null,
    "next": "/users?page=2&limit=20",
    "last": "/users?page=5&limit=20"
  }
}
```

---

## 11. Consistency Validation Tools

### 11.1 Automated Checks

**Implement consistency validation:**
```typescript
// Response interceptor for consistency
@Injectable()
export class ConsistencyInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    return next.handle().pipe(
      map((data) => {
        // Ensure consistent date format
        const transformed = this.transformDates(data);

        // Ensure consistent null handling
        const nullHandled = this.handleNulls(transformed);

        // Wrap in consistent envelope
        return {
          data: nullHandled,
          meta: {
            timestamp: new Date().toISOString(),
          },
        };
      }),
    );
  }

  private transformDates(obj: any): any {
    if (obj instanceof Date) {
      return obj.toISOString();
    }
    if (Array.isArray(obj)) {
      return obj.map((item) => this.transformDates(item));
    }
    if (obj && typeof obj === 'object') {
      return Object.fromEntries(
        Object.entries(obj).map(([key, value]) => [
          key,
          this.transformDates(value),
        ]),
      );
    }
    return obj;
  }

  private handleNulls(obj: any): any {
    // Implement null handling strategy
    return obj;
  }
}
```

---

## 12. Severity Classification

### Critical
- Inconsistent authentication responses
- Different error formats masking issues
- Mixed ID formats causing reference errors

### High
- Inconsistent field naming (breaks clients)
- Mixed null/undefined handling
- Inconsistent date formats
- Different response envelopes

### Medium
- Inconsistent enum casing
- Mixed pagination formats
- Inconsistent boolean naming
- Different empty collection handling

### Low
- Minor naming style variations
- Missing optional fields inconsistent
- Link format variations
- Metadata structure differences

### Info
- Could standardize further
- Documentation improvements
- Consider JSON:API or HAL format
- Consider OpenAPI validation

---

## 13. Output Format

For each finding:

```
FINDING: [API06] Title
SEVERITY: Critical|High|Medium|Low|Info
FILE: path/to/file.ts:lineNumber
ENDPOINTS: GET /users, GET /orders (affected endpoints)
DESCRIPTION: Detailed explanation of the consistency issue
INCONSISTENCY:
```[language]
// Endpoint 1 returns:
{ "user_id": "123" }

// Endpoint 2 returns:
{ "userId": "123" }
```
RECOMMENDATION: How to standardize with example
REFERENCE: https://jsonapi.org/
```
