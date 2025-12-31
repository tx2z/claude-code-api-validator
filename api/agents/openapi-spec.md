---
description: "[Internal] OpenAPI/Swagger spec agent - use /api-validator instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# OpenAPI/Swagger Specification Agent (API03)

Validate OpenAPI/Swagger specifications for:
- Spec completeness
- Schema definitions
- Example values
- Description quality
- Security definitions
- Response schemas
- Error responses documented
- Versioning info
- Server definitions
- Tags organization

---

## 1. Spec Discovery

### 1.1 Locate OpenAPI Files

**Search:**
```
Glob: **/openapi.yaml, **/openapi.json, **/swagger.yaml, **/swagger.json, **/api.yaml, **/api.json, **/docs/api.*, **/spec/*.yaml
```

**Check for:**
- [ ] OpenAPI 3.x specification (preferred)
- [ ] Valid YAML/JSON syntax
- [ ] Single source of truth (not multiple conflicting specs)

### 1.2 Spec Version

**Check for:**
- [ ] OpenAPI 3.0.x or 3.1.x (recommended)
- [ ] Swagger 2.0 should be migrated

**Vulnerable pattern:**
```yaml
# BAD: Outdated Swagger 2.0
swagger: "2.0"
```

**Secure pattern:**
```yaml
# GOOD: Modern OpenAPI 3.1
openapi: 3.1.0
```

---

## 2. Info Section

### 2.1 Required Fields

**Search:**
```
Grep: ^info:|title:|version:|description:
```

**Check for:**
- [ ] title present and descriptive
- [ ] version follows semver
- [ ] description provides context
- [ ] contact information included
- [ ] license specified

**Vulnerable pattern:**
```yaml
# BAD: Minimal info
info:
  title: API
  version: 1
```

**Secure pattern:**
```yaml
# GOOD: Complete info section
info:
  title: User Management API
  version: 2.1.0
  description: |
    API for managing users, roles, and permissions.

    ## Authentication
    This API uses Bearer token authentication. Include the token in the Authorization header.

    ## Rate Limiting
    API calls are limited to 1000 requests per minute per API key.

  contact:
    name: API Support
    email: api-support@example.com
    url: https://support.example.com

  license:
    name: MIT
    url: https://opensource.org/licenses/MIT

  termsOfService: https://example.com/terms

  x-logo:
    url: https://example.com/logo.png
```

### 2.2 Version Management

**Check for:**
- [ ] Version reflects API changes
- [ ] Breaking changes increment major version
- [ ] Version in URL matches spec version

---

## 3. Server Definitions

### 3.1 Server URLs

**Search:**
```
Grep: ^servers:|url:.*http
```

**Check for:**
- [ ] Production server defined
- [ ] Staging/sandbox server for testing
- [ ] HTTPS URLs (not HTTP)
- [ ] No localhost in production specs
- [ ] Variables for customization

**Vulnerable pattern:**
```yaml
# BAD: Insecure/incomplete servers
servers:
  - url: http://api.example.com  # Not HTTPS
  # Missing staging/sandbox
```

**Secure pattern:**
```yaml
# GOOD: Complete server definitions
servers:
  - url: https://api.example.com/v2
    description: Production server

  - url: https://sandbox.api.example.com/v2
    description: Sandbox server for testing

  - url: https://{environment}.api.example.com/{version}
    description: Custom environment
    variables:
      environment:
        default: api
        enum:
          - api
          - sandbox
          - staging
        description: Environment name
      version:
        default: v2
        description: API version
```

---

## 4. Paths and Operations

### 4.1 Path Definitions

**Search:**
```
Grep: ^paths:|^\s+/\w+:|operationId:
```

**Check for:**
- [ ] All endpoints documented
- [ ] Consistent path naming
- [ ] Path parameters documented
- [ ] No duplicate paths

**Vulnerable pattern:**
```yaml
# BAD: Inconsistent/undocumented paths
paths:
  /getUsers:           # Verb in path
    get:
      # Missing operationId, summary, description
      responses:
        200:
          description: OK
```

**Secure pattern:**
```yaml
# GOOD: Well-documented paths
paths:
  /users:
    get:
      operationId: listUsers
      summary: List all users
      description: |
        Returns a paginated list of users.
        Supports filtering by status and role.
      tags:
        - Users
      parameters:
        - $ref: '#/components/parameters/PageParam'
        - $ref: '#/components/parameters/LimitParam'
        - name: status
          in: query
          description: Filter by user status
          schema:
            $ref: '#/components/schemas/UserStatus'
      responses:
        '200':
          $ref: '#/components/responses/UserListResponse'
        '401':
          $ref: '#/components/responses/UnauthorizedError'
```

### 4.2 Operation IDs

**Check for:**
- [ ] All operations have operationId
- [ ] operationId is unique across spec
- [ ] Follows consistent naming (camelCase or snake_case)
- [ ] Descriptive names (not generic)

**Secure pattern:**
```yaml
operationId: createUser        # GOOD
operationId: getUserById       # GOOD
operationId: listUserOrders    # GOOD

# Avoid:
operationId: post1             # BAD: Generic
operationId: create_user_v2    # BAD: Version in operationId
```

### 4.3 HTTP Methods

**Check for:**
- [ ] Appropriate method for operation
- [ ] GET for read operations
- [ ] POST for create operations
- [ ] PUT/PATCH for update operations
- [ ] DELETE for remove operations

---

## 5. Schema Definitions

### 5.1 Component Schemas

**Search:**
```
Grep: components:|schemas:|properties:|type:
```

**Check for:**
- [ ] Reusable schemas in components
- [ ] All properties have types
- [ ] Required fields marked
- [ ] Descriptions for complex fields
- [ ] Examples provided

**Vulnerable pattern:**
```yaml
# BAD: Inline, undocumented schema
paths:
  /users:
    post:
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                name:
                  type: string
                email:
                  type: string
```

**Secure pattern:**
```yaml
# GOOD: Reusable, documented schema
components:
  schemas:
    CreateUserRequest:
      type: object
      description: Request body for creating a new user
      required:
        - email
        - password
        - firstName
      properties:
        email:
          type: string
          format: email
          description: User's email address (must be unique)
          example: user@example.com
          maxLength: 255

        password:
          type: string
          format: password
          description: User's password (min 8 characters)
          minLength: 8
          maxLength: 128

        firstName:
          type: string
          description: User's first name
          example: John
          maxLength: 50

        lastName:
          type: string
          description: User's last name (optional)
          example: Doe
          maxLength: 50

    User:
      type: object
      description: User entity
      properties:
        id:
          type: string
          format: uuid
          description: Unique identifier
          readOnly: true
          example: 123e4567-e89b-12d3-a456-426614174000

        email:
          type: string
          format: email
          example: user@example.com

        firstName:
          type: string
          example: John

        lastName:
          type: string
          example: Doe

        status:
          $ref: '#/components/schemas/UserStatus'

        createdAt:
          type: string
          format: date-time
          readOnly: true
          example: '2025-01-15T10:30:00Z'

    UserStatus:
      type: string
      description: User account status
      enum:
        - active
        - pending
        - suspended
      example: active
```

### 5.2 Data Types and Formats

**Check for:**
- [ ] Correct data types used
- [ ] Formats specified (date-time, email, uri, uuid)
- [ ] String constraints (minLength, maxLength, pattern)
- [ ] Number constraints (minimum, maximum)
- [ ] Array constraints (minItems, maxItems, uniqueItems)

**Reference - Common Formats:**
| Type | Formats |
|------|---------|
| string | date, date-time, email, uri, uuid, hostname, ipv4, ipv6, password |
| integer | int32, int64 |
| number | float, double |

**Secure pattern:**
```yaml
properties:
  age:
    type: integer
    format: int32
    minimum: 0
    maximum: 150
    description: User's age in years

  email:
    type: string
    format: email
    maxLength: 255
    pattern: '^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'

  price:
    type: number
    format: double
    minimum: 0
    exclusiveMinimum: true
    description: Price in USD

  tags:
    type: array
    items:
      type: string
    minItems: 1
    maxItems: 10
    uniqueItems: true
```

### 5.3 Nullable and Optional

**Check for:**
- [ ] nullable used for fields that can be null
- [ ] Required array lists mandatory fields
- [ ] Default values where appropriate

**Secure pattern:**
```yaml
properties:
  middleName:
    type: string
    nullable: true
    description: User's middle name (can be null)

  role:
    type: string
    default: user
    enum:
      - user
      - admin
      - moderator
```

---

## 6. Example Values

### 6.1 Schema Examples

**Search:**
```
Grep: example:|examples:
```

**Check for:**
- [ ] All schemas have examples
- [ ] Examples are realistic
- [ ] Multiple examples for complex types
- [ ] Examples match schema constraints

**Secure pattern:**
```yaml
components:
  schemas:
    Order:
      type: object
      properties:
        id:
          type: string
          example: ord_12345

        items:
          type: array
          items:
            $ref: '#/components/schemas/OrderItem'

        total:
          type: number
          example: 99.99

      example:
        id: ord_12345
        items:
          - productId: prod_abc
            quantity: 2
            price: 29.99
          - productId: prod_xyz
            quantity: 1
            price: 39.99
        total: 99.97
```

### 6.2 Request/Response Examples

**Check for:**
- [ ] Request body examples
- [ ] Response examples for each status
- [ ] Error response examples
- [ ] Named examples for variations

**Secure pattern:**
```yaml
paths:
  /users:
    post:
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateUserRequest'
            examples:
              basic:
                summary: Basic user creation
                value:
                  email: user@example.com
                  password: secureP@ss123
                  firstName: John
              complete:
                summary: User with all fields
                value:
                  email: user@example.com
                  password: secureP@ss123
                  firstName: John
                  lastName: Doe
      responses:
        '201':
          description: User created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
              example:
                id: 123e4567-e89b-12d3-a456-426614174000
                email: user@example.com
                firstName: John
                status: pending
                createdAt: '2025-01-15T10:30:00Z'
```

---

## 7. Security Definitions

### 7.1 Security Schemes

**Search:**
```
Grep: securitySchemes:|security:|bearerAuth|apiKey|oauth2|openIdConnect
```

**Check for:**
- [ ] Security schemes defined
- [ ] Security applied to operations
- [ ] Multiple auth methods if needed
- [ ] Scopes for OAuth2

**Vulnerable pattern:**
```yaml
# BAD: No security defined
paths:
  /users:
    get:
      # No security requirement
      responses:
        '200':
          description: OK
```

**Secure pattern:**
```yaml
# GOOD: Comprehensive security
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: |
        JWT token obtained from /auth/login endpoint.
        Include in Authorization header as: Bearer <token>

    apiKey:
      type: apiKey
      in: header
      name: X-API-Key
      description: API key for server-to-server communication

    oauth2:
      type: oauth2
      description: OAuth 2.0 authentication
      flows:
        authorizationCode:
          authorizationUrl: https://auth.example.com/authorize
          tokenUrl: https://auth.example.com/token
          refreshUrl: https://auth.example.com/refresh
          scopes:
            read:users: Read user information
            write:users: Create and update users
            admin: Full administrative access

# Global security (default)
security:
  - bearerAuth: []

# Per-operation override
paths:
  /users:
    get:
      security:
        - bearerAuth: []
        - oauth2:
            - read:users
      responses:
        '200':
          description: OK
        '401':
          $ref: '#/components/responses/UnauthorizedError'
        '403':
          $ref: '#/components/responses/ForbiddenError'

  /auth/login:
    post:
      security: []  # No auth required
      summary: Authenticate user
```

### 7.2 Security in Documentation

**Check for:**
- [ ] Authentication described in info
- [ ] Token acquisition documented
- [ ] Scopes explained
- [ ] Error responses for auth failures

---

## 8. Response Schemas

### 8.1 Success Responses

**Search:**
```
Grep: responses:|'200':|'201':|'204':
```

**Check for:**
- [ ] All success codes documented
- [ ] Response schemas defined
- [ ] Headers documented if relevant
- [ ] Content-Type specified

**Secure pattern:**
```yaml
components:
  responses:
    UserResponse:
      description: Single user response
      content:
        application/json:
          schema:
            type: object
            properties:
              data:
                $ref: '#/components/schemas/User'
              meta:
                $ref: '#/components/schemas/ResponseMeta'

    UserListResponse:
      description: Paginated list of users
      content:
        application/json:
          schema:
            type: object
            properties:
              data:
                type: array
                items:
                  $ref: '#/components/schemas/User'
              meta:
                $ref: '#/components/schemas/PaginationMeta'
              links:
                $ref: '#/components/schemas/PaginationLinks'

    NoContentResponse:
      description: Operation successful, no content returned
```

### 8.2 Error Responses

**Search:**
```
Grep: '400':|'401':|'403':|'404':|'422':|'429':|'500':
```

**Check for:**
- [ ] Common errors documented (400, 401, 403, 404, 500)
- [ ] Error schema consistent
- [ ] Error codes and messages
- [ ] Validation error details

**Secure pattern:**
```yaml
components:
  schemas:
    Error:
      type: object
      required:
        - code
        - message
      properties:
        code:
          type: string
          description: Machine-readable error code
          example: VALIDATION_ERROR

        message:
          type: string
          description: Human-readable error message
          example: Validation failed

        details:
          type: array
          items:
            $ref: '#/components/schemas/ErrorDetail'

        requestId:
          type: string
          description: Request ID for support
          example: req_abc123

    ErrorDetail:
      type: object
      properties:
        field:
          type: string
          description: Field that caused the error
          example: email

        message:
          type: string
          description: Specific error message
          example: Invalid email format

        code:
          type: string
          description: Error code for this field
          example: INVALID_FORMAT

  responses:
    BadRequestError:
      description: Bad request - validation failed
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
          example:
            code: VALIDATION_ERROR
            message: Validation failed
            details:
              - field: email
                message: Invalid email format
                code: INVALID_FORMAT

    UnauthorizedError:
      description: Authentication required
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
          example:
            code: UNAUTHORIZED
            message: Authentication token is missing or invalid

    ForbiddenError:
      description: Permission denied
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
          example:
            code: FORBIDDEN
            message: You do not have permission to access this resource

    NotFoundError:
      description: Resource not found
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
          example:
            code: NOT_FOUND
            message: The requested resource was not found

    RateLimitError:
      description: Rate limit exceeded
      headers:
        X-RateLimit-Limit:
          schema:
            type: integer
          description: Request limit per minute
        X-RateLimit-Remaining:
          schema:
            type: integer
          description: Remaining requests
        X-RateLimit-Reset:
          schema:
            type: integer
          description: Unix timestamp when limit resets
        Retry-After:
          schema:
            type: integer
          description: Seconds to wait before retrying
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
          example:
            code: RATE_LIMIT_EXCEEDED
            message: Too many requests, please try again later

    InternalError:
      description: Internal server error
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
          example:
            code: INTERNAL_ERROR
            message: An unexpected error occurred
            requestId: req_abc123
```

---

## 9. Tags Organization

### 9.1 Tag Definitions

**Search:**
```
Grep: ^tags:|^\s+-\s+name:
```

**Check for:**
- [ ] All operations have tags
- [ ] Tags defined at root level
- [ ] Tag descriptions provided
- [ ] Logical grouping

**Secure pattern:**
```yaml
tags:
  - name: Users
    description: User management operations
    externalDocs:
      description: User API Guide
      url: https://docs.example.com/users

  - name: Authentication
    description: Authentication and authorization

  - name: Orders
    description: Order management

  - name: Products
    description: Product catalog operations

  - name: Admin
    description: Administrative operations (requires admin role)

paths:
  /users:
    get:
      tags:
        - Users
      operationId: listUsers
```

### 9.2 Tag Ordering

**Check for:**
- [ ] Tags ordered logically
- [ ] Most important/common first
- [ ] Admin/internal last

---

## 10. Parameters

### 10.1 Reusable Parameters

**Search:**
```
Grep: parameters:|^\s+-\s+\$ref.*parameters
```

**Check for:**
- [ ] Common parameters in components
- [ ] Path parameters documented
- [ ] Query parameters have descriptions
- [ ] Parameter constraints defined

**Secure pattern:**
```yaml
components:
  parameters:
    PageParam:
      name: page
      in: query
      description: Page number (1-indexed)
      schema:
        type: integer
        minimum: 1
        default: 1
      example: 1

    LimitParam:
      name: limit
      in: query
      description: Items per page (max 100)
      schema:
        type: integer
        minimum: 1
        maximum: 100
        default: 20
      example: 20

    SortParam:
      name: sort
      in: query
      description: Sort field and direction
      schema:
        type: string
        pattern: '^[a-zA-Z]+:(asc|desc)$'
      example: createdAt:desc

    IdPathParam:
      name: id
      in: path
      required: true
      description: Resource identifier
      schema:
        type: string
        format: uuid
      example: 123e4567-e89b-12d3-a456-426614174000
```

### 10.2 Header Parameters

**Check for:**
- [ ] Custom headers documented
- [ ] Correlation/request ID headers
- [ ] Pagination headers in response

---

## 11. External Documentation

### 11.1 External Docs Links

**Search:**
```
Grep: externalDocs:
```

**Check for:**
- [ ] API guide link
- [ ] Authentication guide
- [ ] SDK documentation
- [ ] Changelog link

**Secure pattern:**
```yaml
externalDocs:
  description: Complete API Documentation
  url: https://docs.example.com/api

info:
  x-documentation:
    - title: Getting Started
      url: https://docs.example.com/getting-started
    - title: Authentication
      url: https://docs.example.com/auth
    - title: Rate Limiting
      url: https://docs.example.com/rate-limiting
    - title: Changelog
      url: https://docs.example.com/changelog
```

---

## 12. Webhooks (OpenAPI 3.1)

### 12.1 Webhook Definitions

**Search:**
```
Grep: webhooks:
```

**Check for:**
- [ ] Webhook events documented
- [ ] Payload schemas defined
- [ ] Security/signature verification
- [ ] Retry policies documented

**Secure pattern:**
```yaml
webhooks:
  orderCreated:
    post:
      summary: Order created webhook
      description: |
        Sent when a new order is created.
        Verify signature using X-Webhook-Signature header.
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                event:
                  type: string
                  const: order.created
                timestamp:
                  type: string
                  format: date-time
                data:
                  $ref: '#/components/schemas/Order'
      responses:
        '200':
          description: Webhook processed successfully
```

---

## 13. Severity Classification

### Critical
- No security schemes defined
- Missing authentication on protected endpoints
- Sensitive data in examples (real emails, passwords)
- Production secrets in spec

### High
- Missing error responses (401, 403, 404)
- No request body validation schemas
- Incomplete response schemas
- Missing required field constraints

### Medium
- Missing descriptions on operations
- No examples provided
- Inconsistent naming conventions
- Missing pagination documentation

### Low
- Missing tag descriptions
- No external documentation links
- Generic operationIds
- Missing contact/license info

### Info
- Swagger 2.0 instead of OpenAPI 3.x
- Missing webhooks documentation
- No x-extensions for tooling
- Could use more schema refs

---

## 14. Validation Tools

### Recommended Tools

**Spectral (Linting):**
```bash
spectral lint openapi.yaml
```

**OpenAPI Generator (Validation):**
```bash
openapi-generator validate -i openapi.yaml
```

**Swagger Editor:**
```
https://editor.swagger.io/
```

---

## 15. Output Format

For each finding:

```
FINDING: [API03] Title
SEVERITY: Critical|High|Medium|Low|Info
FILE: path/to/openapi.yaml:lineNumber
LOCATION: paths./users.get | components.schemas.User
DESCRIPTION: Detailed explanation of the specification issue
SPEC:
```yaml
# Current specification
```
REMEDIATION: How to fix with example
REFERENCE: https://swagger.io/specification/
```
