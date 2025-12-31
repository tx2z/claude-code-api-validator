---
description: "[Internal] API versioning agent - use /api-validator instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# API Versioning Agent (API07)

Validate API versioning implementations for:
- Version strategy (URL, header, query)
- Backward compatibility
- Deprecation notices
- Migration guides
- Version documentation
- Breaking change detection

---

## 1. Version Strategy

### 1.1 Identify Versioning Approach

**Search:**
```
Grep: /v[0-9]+/|/api/v[0-9]+|X-API-Version|api-version|version=|@Version
Glob: **/*.controller.ts, **/*.ts, **/routes/*.js, **/urls.py, **/routes/*.go
```

**Check for:**
- [ ] Consistent versioning strategy used
- [ ] Version clearly visible/accessible
- [ ] Default version defined
- [ ] Version negotiation documented

**Strategy Options:**

**1. URL Path Versioning (Recommended):**
```typescript
// GOOD: Clear, cacheable, easy to route
/api/v1/users
/api/v2/users

// Implementation (Express)
app.use('/api/v1', v1Router);
app.use('/api/v2', v2Router);

// Implementation (NestJS)
@Controller({ path: 'users', version: '1' })
export class UsersV1Controller {}

@Controller({ path: 'users', version: '2' })
export class UsersV2Controller {}
```

**2. Header Versioning:**
```typescript
// Header: X-API-Version: 2 or Accept: application/vnd.api+json; version=2

// Implementation
const versionMiddleware = (req, res, next) => {
  const version = req.headers['x-api-version'] || '1';
  req.apiVersion = parseInt(version, 10);
  next();
};
```

**3. Query Parameter Versioning:**
```typescript
// /api/users?version=2
// Less recommended - affects caching, logging
```

### 1.2 Version Format

**Search:**
```
Grep: v[0-9]+\.[0-9]+|version.*[0-9]+\.[0-9]+
```

**Check for:**
- [ ] Consistent version format
- [ ] Major version in URL/header
- [ ] Full semver in response headers (optional)

**Secure pattern:**
```typescript
// GOOD: Major version in URL, full version in header
// URL: /api/v2/users
// Response Header: X-API-Version: 2.3.1

// Implementation
app.use((req, res, next) => {
  res.setHeader('X-API-Version', '2.3.1');
  next();
});
```

### 1.3 Default Version

**Check for:**
- [ ] Default version specified
- [ ] Redirect or serve default for unversioned requests
- [ ] Clear documentation of default behavior

**Secure pattern:**
```typescript
// GOOD: Handle unversioned requests
const DEFAULT_VERSION = 2;

app.get('/api/users', (req, res) => {
  // Option 1: Redirect to versioned endpoint
  res.redirect(301, `/api/v${DEFAULT_VERSION}/users`);

  // Option 2: Serve default version with header
  res.setHeader('X-API-Version', DEFAULT_VERSION);
  return handleV2Users(req, res);
});

// NestJS
app.enableVersioning({
  type: VersioningType.URI,
  defaultVersion: '2',
});
```

---

## 2. Backward Compatibility

### 2.1 Additive Changes (Non-Breaking)

**Search:**
```
Grep: @deprecated|optional|default.*=|backward|compat
```

**Check for:**
- [ ] New fields are optional
- [ ] New endpoints don't break existing
- [ ] Response expansion handled gracefully
- [ ] Default values for new parameters

**Non-Breaking Changes:**
```typescript
// GOOD: Additive changes within same version

// Original response
{
  "id": "123",
  "name": "John"
}

// Updated response (backward compatible)
{
  "id": "123",
  "name": "John",
  "email": "john@example.com",  // New optional field
  "createdAt": "2025-01-15T10:00:00Z"  // New optional field
}

// Original request (still works)
{ "name": "John" }

// Updated request supports more (optional)
{
  "name": "John",
  "email": "john@example.com"  // New optional field
}
```

### 2.2 Breaking Changes

**Search:**
```
Grep: breaking|BREAKING|removed|renamed|required|mandatory
```

**Check for:**
- [ ] Breaking changes require new version
- [ ] No removal of fields in same version
- [ ] No type changes in same version
- [ ] No required field additions in same version

**Breaking Changes (Require New Version):**
```typescript
// v1: Original
{
  "id": "123",
  "fullName": "John Doe",
  "status": "active"
}

// v2: Breaking changes
{
  "id": "123",
  "firstName": "John",      // Renamed from fullName
  "lastName": "Doe",        // Split from fullName
  "status": "ACTIVE",       // Changed to uppercase
  "email": "john@example.com"  // Now required
}
```

### 2.3 Field Type Consistency

**Search:**
```
Grep: type:|@IsString|@IsNumber|@IsBoolean|@IsArray
```

**Check for:**
- [ ] Field types never change within version
- [ ] Nullable to non-nullable is breaking
- [ ] Array to object is breaking
- [ ] String to number is breaking

**Vulnerable pattern:**
```typescript
// BAD: Type change within same version
// v1 initial
{ "price": "99.99" }  // String

// v1 updated (BREAKING!)
{ "price": 99.99 }    // Number
```

**Secure pattern:**
```typescript
// GOOD: New version for type changes
// v1
{ "price": "99.99" }

// v2
{ "price": 99.99, "priceFormatted": "$99.99" }
```

---

## 3. Deprecation Notices

### 3.1 Deprecation Headers

**Search:**
```
Grep: Deprecation|Sunset|deprecated|@Deprecated|Warning.*deprecated
```

**Check for:**
- [ ] Deprecation header on deprecated endpoints
- [ ] Sunset header with removal date
- [ ] Link to migration documentation
- [ ] Advance notice period (min 6 months recommended)

**Secure pattern:**
```typescript
// GOOD: Proper deprecation headers
@Get('users')
@Header('Deprecation', 'true')
@Header('Sunset', 'Sat, 01 Jun 2025 00:00:00 GMT')
@Header('Link', '</api/v2/users>; rel="successor-version"')
async getUsers() {
  // v1 implementation
}

// Middleware for deprecated routes
const deprecationMiddleware = (sunset: Date, successorUrl: string) => {
  return (req, res, next) => {
    res.setHeader('Deprecation', 'true');
    res.setHeader('Sunset', sunset.toUTCString());
    res.setHeader('Link', `<${successorUrl}>; rel="successor-version"`);

    // Optional: Add warning header
    res.setHeader('Warning', '299 - "This endpoint is deprecated"');

    next();
  };
};

app.get('/api/v1/users',
  deprecationMiddleware(new Date('2025-06-01'), '/api/v2/users'),
  v1UsersHandler
);
```

### 3.2 Response Body Deprecation

**Check for:**
- [ ] Deprecated fields marked in response
- [ ] Deprecation info in metadata
- [ ] Alternative field indicated

**Secure pattern:**
```typescript
// GOOD: Deprecation info in response
{
  "data": {
    "id": "123",
    "fullName": "John Doe",  // Deprecated
    "firstName": "John",      // New field
    "lastName": "Doe"         // New field
  },
  "meta": {
    "deprecations": [
      {
        "field": "fullName",
        "message": "Use firstName and lastName instead",
        "sunset": "2025-06-01"
      }
    ]
  }
}
```

### 3.3 OpenAPI Deprecation

**Search:**
```
Grep: deprecated.*true|deprecated:\s+true
```

**Check for:**
- [ ] deprecated: true in OpenAPI spec
- [ ] Deprecation description
- [ ] Alternative documented

**Secure pattern:**
```yaml
# GOOD: OpenAPI deprecation
paths:
  /api/v1/users:
    get:
      deprecated: true
      description: |
        **DEPRECATED** - Use `/api/v2/users` instead.
        This endpoint will be removed on 2025-06-01.

        Migration guide: https://docs.example.com/migration/v1-to-v2

      responses:
        '200':
          description: Success
          headers:
            Deprecation:
              schema:
                type: string
              example: 'true'
            Sunset:
              schema:
                type: string
              example: 'Sat, 01 Jun 2025 00:00:00 GMT'
```

---

## 4. Migration Guides

### 4.1 Migration Documentation

**Search:**
```
Glob: **/docs/*migration*, **/MIGRATION*, **/CHANGELOG*, **/UPGRADE*
Grep: migration|upgrade|breaking.*change
```

**Check for:**
- [ ] Migration guide for each major version
- [ ] Breaking changes listed
- [ ] Code examples for migration
- [ ] Automated migration tools (if applicable)

**Secure pattern (MIGRATION.md):**
```markdown
# Migration Guide: v1 to v2

## Breaking Changes

### 1. User Resource Changes

| v1 Field | v2 Field | Notes |
|----------|----------|-------|
| `fullName` | `firstName`, `lastName` | Split into separate fields |
| `status` (lowercase) | `status` (UPPERCASE) | Enum values now uppercase |
| `address` (string) | `address` (object) | Changed to structured object |

### 2. Authentication Changes

- Bearer token format changed
- New required scope: `users:read`

## Migration Steps

### Step 1: Update User Response Handling

**Before (v1):**
```javascript
const user = await api.getUser(id);
console.log(user.fullName);
```

**After (v2):**
```javascript
const user = await api.getUser(id);
console.log(`${user.firstName} ${user.lastName}`);
```

### Step 2: Update Status Enum Values

**Before (v1):**
```javascript
if (user.status === 'active') { ... }
```

**After (v2):**
```javascript
if (user.status === 'ACTIVE') { ... }
```

## Deprecation Timeline

| Date | Action |
|------|--------|
| 2025-01-15 | v2 released, v1 deprecated |
| 2025-04-15 | v1 returns deprecation warnings |
| 2025-06-01 | v1 disabled |
```

### 4.2 Changelog

**Check for:**
- [ ] CHANGELOG.md maintained
- [ ] Semantic versioning followed
- [ ] Breaking changes clearly marked
- [ ] Each release documented

**Secure pattern (CHANGELOG.md):**
```markdown
# Changelog

All notable changes to this API will be documented in this file.

## [2.0.0] - 2025-01-15

### Breaking Changes
- `GET /users`: `fullName` field split into `firstName` and `lastName`
- `GET /users`: `status` enum values changed to uppercase
- `POST /users`: `email` is now required

### Added
- `GET /users/:id/preferences`: New endpoint for user preferences
- `PATCH /users/:id`: Support for partial updates
- Pagination: New cursor-based pagination option

### Changed
- Rate limiting increased from 100 to 500 requests/minute
- Error responses now include `requestId` field

### Deprecated
- `GET /api/v1/*`: All v1 endpoints deprecated

### Security
- Fixed BOLA vulnerability in user endpoint

## [1.5.0] - 2024-10-01
...
```

---

## 5. Version Documentation

### 5.1 Version in API Docs

**Search:**
```
Glob: **/openapi*.yaml, **/swagger*.yaml, **/docs/api*
Grep: version:|basePath|servers:
```

**Check for:**
- [ ] Version clearly stated in docs
- [ ] Multiple versions documented
- [ ] Version selector in documentation
- [ ] Changelog linked

**Secure pattern:**
```yaml
# OpenAPI spec with version info
openapi: 3.1.0
info:
  title: My API
  version: 2.3.1
  description: |
    ## API Version: 2.x

    **Current Version:** 2.3.1
    **Minimum Supported Version:** 2.0.0

    ### Version History
    - v2.3.1 (2025-01-15): Bug fixes
    - v2.3.0 (2025-01-01): Added preferences endpoint
    - v2.0.0 (2024-06-01): Major update - see migration guide

    ### Deprecated Versions
    - v1.x: Deprecated, sunset 2025-06-01

servers:
  - url: https://api.example.com/v2
    description: Production (v2)
  - url: https://api.example.com/v1
    description: Production (v1) - DEPRECATED
```

### 5.2 Version Discovery Endpoint

**Check for:**
- [ ] Version info endpoint available
- [ ] Supported versions listed
- [ ] Deprecation info included

**Secure pattern:**
```typescript
// GOOD: Version discovery endpoint
@Get('/api/versions')
getVersions() {
  return {
    current: '2.3.1',
    supported: [
      {
        version: '2',
        status: 'current',
        baseUrl: '/api/v2',
      },
      {
        version: '1',
        status: 'deprecated',
        baseUrl: '/api/v1',
        sunset: '2025-06-01',
        migrationGuide: 'https://docs.example.com/migration/v1-to-v2',
      },
    ],
    minimum: '2.0.0',
    documentation: 'https://docs.example.com/api',
  };
}
```

---

## 6. Breaking Change Detection

### 6.1 Schema Comparison

**Search:**
```
Glob: **/openapi*.yaml, **/*.dto.ts, **/schemas/*.ts
Grep: @IsOptional|required|type:|nullable
```

**Check for:**
- [ ] Required fields not added to existing endpoints
- [ ] Field types not changed
- [ ] Response fields not removed
- [ ] Enum values not removed

**Detection Rules:**

| Change Type | Breaking? | Action |
|------------|-----------|--------|
| Add optional request field | No | Safe |
| Add required request field | YES | New version |
| Add response field | No | Safe |
| Remove response field | YES | New version |
| Change field type | YES | New version |
| Remove enum value | YES | New version |
| Add enum value | No | Safe |
| Change URL | YES | New version |
| Change HTTP method | YES | New version |
| Add new endpoint | No | Safe |
| Remove endpoint | YES | New version |

### 6.2 Automated Breaking Change Detection

**Secure pattern:**
```typescript
// CI/CD check for breaking changes
// openapi-diff.js
const { diff } = require('openapi-diff');

async function checkBreakingChanges() {
  const oldSpec = require('./openapi.v1.json');
  const newSpec = require('./openapi.json');

  const result = await diff(oldSpec, newSpec);

  if (result.breakingDifferencesFound) {
    console.error('Breaking changes detected:');
    result.breakingDifferences.forEach((d) => {
      console.error(`- ${d.type}: ${d.path}`);
    });
    process.exit(1);
  }

  console.log('No breaking changes detected');
}

checkBreakingChanges();
```

---

## 7. Version Lifecycle

### 7.1 Version States

**Check for:**
- [ ] Clear lifecycle states defined
- [ ] Timeline for each state
- [ ] Communication plan

**Version Lifecycle:**
```
Current -> Maintained -> Deprecated -> Sunset -> Removed

Current:     Actively developed, new features added
Maintained:  Bug fixes and security updates only
Deprecated:  No updates, sunset date announced
Sunset:      Final warning period
Removed:     Returns 410 Gone or redirects
```

### 7.2 Sunset Handling

**Search:**
```
Grep: 410|Gone|sunset|removed|disabled
```

**Check for:**
- [ ] 410 Gone for sunsetted endpoints
- [ ] Redirect to current version (optional)
- [ ] Clear error message with migration info

**Secure pattern:**
```typescript
// GOOD: Sunset endpoint handling
app.all('/api/v0/*', (req, res) => {
  res.status(410).json({
    error: {
      code: 'VERSION_SUNSET',
      message: 'API v0 has been removed',
      details: {
        sunset: '2024-01-01',
        currentVersion: 'v2',
        migrationGuide: 'https://docs.example.com/migration',
      },
    },
  });
});

// Or redirect
app.all('/api/v0/*', (req, res) => {
  const newPath = req.path.replace('/api/v0', '/api/v2');
  res.redirect(301, newPath);
});
```

---

## 8. Multi-Version Maintenance

### 8.1 Code Organization

**Search:**
```
Glob: **/v1/**, **/v2/**, **/versions/**
```

**Check for:**
- [ ] Version-specific code organized
- [ ] Shared code properly abstracted
- [ ] Clear version boundaries

**Secure patterns:**

**Option 1: Folder per version:**
```
src/
├── v1/
│   ├── controllers/
│   ├── services/
│   └── dto/
├── v2/
│   ├── controllers/
│   ├── services/
│   └── dto/
└── shared/
    ├── entities/
    └── utils/
```

**Option 2: Version decorators:**
```typescript
// NestJS versioning
@Controller('users')
export class UsersController {
  @Version('1')
  @Get()
  findAllV1() {
    return this.usersService.findAllV1();
  }

  @Version('2')
  @Get()
  findAllV2() {
    return this.usersService.findAllV2();
  }
}
```

**Option 3: Transformation layer:**
```typescript
// Single implementation with version transformation
@Get('users')
async getUsers(@Version() version: number) {
  const users = await this.userService.findAll();

  if (version === 1) {
    return users.map(transformToV1);
  }

  return users.map(transformToV2);
}

function transformToV1(user) {
  return {
    id: user.id,
    fullName: `${user.firstName} ${user.lastName}`,
    status: user.status.toLowerCase(),
  };
}

function transformToV2(user) {
  return {
    id: user.id,
    firstName: user.firstName,
    lastName: user.lastName,
    status: user.status,
  };
}
```

---

## 9. Framework-Specific Patterns

### Express.js
```typescript
// Version routing
const v1Router = express.Router();
const v2Router = express.Router();

app.use('/api/v1', v1Router);
app.use('/api/v2', v2Router);
```

### NestJS
```typescript
// main.ts
app.enableVersioning({
  type: VersioningType.URI,
  defaultVersion: '2',
});

// Controller
@Controller({ path: 'users', version: ['1', '2'] })
```

### FastAPI (Python)
```python
from fastapi import APIRouter

v1_router = APIRouter(prefix="/api/v1")
v2_router = APIRouter(prefix="/api/v2")

app.include_router(v1_router)
app.include_router(v2_router)
```

### Django REST Framework
```python
# urls.py
urlpatterns = [
    path('api/v1/', include('myapp.urls_v1')),
    path('api/v2/', include('myapp.urls_v2')),
]

# Or using versioning classes
REST_FRAMEWORK = {
    'DEFAULT_VERSIONING_CLASS': 'rest_framework.versioning.URLPathVersioning',
    'DEFAULT_VERSION': '2',
    'ALLOWED_VERSIONS': ['1', '2'],
}
```

### Spring Boot (Java)
```java
@RestController
@RequestMapping("/api/v1/users")
public class UsersV1Controller { }

@RestController
@RequestMapping("/api/v2/users")
public class UsersV2Controller { }
```

### Laravel (PHP)
```php
// routes/api.php
Route::prefix('v1')->group(function () {
    Route::get('/users', [UserV1Controller::class, 'index']);
});

Route::prefix('v2')->group(function () {
    Route::get('/users', [UserV2Controller::class, 'index']);
});
```

### Gin (Go)
```go
v1 := router.Group("/api/v1")
{
    v1.GET("/users", v1GetUsers)
}

v2 := router.Group("/api/v2")
{
    v2.GET("/users", v2GetUsers)
}
```

---

## 10. Severity Classification

### Critical
- Breaking changes without version bump
- Deprecated endpoints removed without notice
- No versioning strategy in production API
- Sunset endpoints with no warning

### High
- Missing deprecation headers
- No migration documentation
- Required fields added without version bump
- Type changes within same version

### Medium
- No sunset date for deprecated endpoints
- Missing changelog
- Inconsistent versioning strategy
- No version discovery endpoint

### Low
- Version not in response headers
- Missing deprecation timeline
- No automated breaking change detection
- Sparse migration guides

### Info
- Consider semver for versions
- Could add version negotiation
- Consider API versioning in SDKs
- Could improve deprecation notices

---

## 11. Output Format

For each finding:

```
FINDING: [API07] Title
SEVERITY: Critical|High|Medium|Low|Info
FILE: path/to/file.ts:lineNumber
VERSION: v1 -> v2 (if applicable)
DESCRIPTION: Detailed explanation of the versioning issue
CHANGE:
```[language]
// Before (v1)
{ "fullName": "John Doe" }

// After (v2)
{ "firstName": "John", "lastName": "Doe" }
```
IMPACT: How this affects API consumers
REMEDIATION: Steps to properly version this change
REFERENCE: https://semver.org/
```
