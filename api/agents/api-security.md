---
description: "[Internal] API security agent - use /api-validator instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# API Security Agent (API04)

Validate API security implementations for:
- Authentication implementation
- Authorization patterns
- Rate limiting
- Input validation
- Output sanitization
- CORS configuration
- API key management
- JWT best practices
- OAuth implementation
- Sensitive data in URLs
- Error message exposure

---

## 1. Authentication Implementation

### 1.1 Authentication Mechanisms

**Search:**
```
Grep: Bearer|Authorization|jwt|jsonwebtoken|passport|authenticate|@UseGuards|@Authenticated
Glob: **/*.ts, **/*.js, **/*.py, **/*.go, **/*.java, **/*.php
```

**Check for:**
- [ ] Authentication on all protected endpoints
- [ ] Token validation on every request
- [ ] Secure token storage
- [ ] Token refresh mechanism

**Vulnerable pattern (Node.js/Express):**
```typescript
// BAD: No authentication
app.get('/api/users', async (req, res) => {
  const users = await User.find();
  res.json(users);
});

// BAD: Authentication only on some routes
app.get('/api/users', authenticateMiddleware, handler);
app.get('/api/users/:id', handler);  // Missing auth!
```

**Secure pattern:**
```typescript
// GOOD: Global authentication with explicit public routes
app.use('/api', authenticateMiddleware);

// Public routes explicitly marked
app.get('/api/health', (req, res) => res.json({ status: 'ok' }));
app.post('/api/auth/login', loginHandler);
app.post('/api/auth/register', registerHandler);

// All other routes require authentication
app.get('/api/users', listUsersHandler);
app.get('/api/users/:id', getUserHandler);
```

**Secure pattern (NestJS):**
```typescript
// GOOD: Global guard with @Public() decorator
@Module({
  providers: [
    { provide: APP_GUARD, useClass: JwtAuthGuard },
  ],
})
export class AppModule {}

@Controller('auth')
export class AuthController {
  @Public()
  @Post('login')
  login(@Body() dto: LoginDto) { ... }
}
```

### 1.2 JWT Implementation

**Search:**
```
Grep: jwt\.sign|jwt\.verify|JwtModule|jsonwebtoken|JWT_SECRET|expiresIn|algorithm
```

**Check for:**
- [ ] Strong secret (256+ bits)
- [ ] Secret from environment variable
- [ ] Token expiration configured (15-60 min for access tokens)
- [ ] Refresh token mechanism
- [ ] Algorithm explicitly specified (not 'none')
- [ ] Audience and issuer validated

**Vulnerable patterns:**
```typescript
// BAD: Hardcoded secret
const token = jwt.sign(payload, 'my-secret-key');

// BAD: Weak secret
JWT_SECRET=password123

// BAD: No expiration
const token = jwt.sign(payload, secret);

// BAD: Long expiration
const token = jwt.sign(payload, secret, { expiresIn: '30d' });

// BAD: Algorithm not specified (vulnerable to 'none' attack)
const decoded = jwt.verify(token, secret);
```

**Secure pattern:**
```typescript
// GOOD: Strong configuration
const accessToken = jwt.sign(
  { sub: user.id, email: user.email },
  process.env.JWT_SECRET, // 256+ bit secret from env
  {
    algorithm: 'HS256',
    expiresIn: '15m',
    issuer: 'api.example.com',
    audience: 'example.com',
  }
);

const refreshToken = jwt.sign(
  { sub: user.id, tokenVersion: user.tokenVersion },
  process.env.JWT_REFRESH_SECRET,
  { algorithm: 'HS256', expiresIn: '7d' }
);

// Verification with all options
const decoded = jwt.verify(token, process.env.JWT_SECRET, {
  algorithms: ['HS256'],
  issuer: 'api.example.com',
  audience: 'example.com',
});
```

### 1.3 API Key Authentication

**Search:**
```
Grep: X-API-Key|api[_-]?key|API_KEY|apiKey
```

**Check for:**
- [ ] API keys stored securely (hashed)
- [ ] Keys rotatable
- [ ] Key scoping (per-client permissions)
- [ ] Rate limiting per key
- [ ] Key revocation mechanism

**Secure pattern:**
```typescript
// GOOD: API key middleware
const validateApiKey = async (req, res, next) => {
  const apiKey = req.headers['x-api-key'];

  if (!apiKey) {
    return res.status(401).json({ error: 'API key required' });
  }

  // Hash the key for comparison (keys stored hashed)
  const hashedKey = crypto.createHash('sha256').update(apiKey).digest('hex');
  const client = await ApiKey.findOne({ keyHash: hashedKey, active: true });

  if (!client) {
    return res.status(401).json({ error: 'Invalid API key' });
  }

  // Check expiration
  if (client.expiresAt && client.expiresAt < new Date()) {
    return res.status(401).json({ error: 'API key expired' });
  }

  req.client = client;
  next();
};
```

---

## 2. Authorization Patterns

### 2.1 Role-Based Access Control (RBAC)

**Search:**
```
Grep: @Roles|@RequireRoles|hasRole|role.*check|ROLE_|permission
```

**Check for:**
- [ ] Roles defined and documented
- [ ] Role checks on protected endpoints
- [ ] Principle of least privilege
- [ ] Role hierarchy (if applicable)

**Vulnerable pattern:**
```typescript
// BAD: No role check
@Delete('users/:id')
async deleteUser(@Param('id') id: string) {
  return this.userService.delete(id);
}
```

**Secure pattern:**
```typescript
// GOOD: Role-based authorization
@Delete('users/:id')
@Roles(Role.ADMIN)
async deleteUser(@Param('id') id: string) {
  return this.userService.delete(id);
}

// GOOD: Multiple roles
@Get('reports')
@Roles(Role.ADMIN, Role.MANAGER)
async getReports() {
  return this.reportService.findAll();
}
```

### 2.2 Object-Level Authorization (BOLA Prevention)

**Search:**
```
Grep: @Param\(['"]id|findOne|findById|:id|/:.*Id
```

**Check for:**
- [ ] Ownership verification before access
- [ ] User can only access own resources
- [ ] Admin bypass is intentional and documented

**Vulnerable pattern:**
```typescript
// BAD: IDOR/BOLA vulnerability
@Get('orders/:id')
async getOrder(@Param('id') id: string) {
  // No ownership check - any user can access any order!
  return this.orderService.findById(id);
}
```

**Secure pattern:**
```typescript
// GOOD: Ownership verification
@Get('orders/:id')
async getOrder(
  @Param('id') id: string,
  @CurrentUser() user: User
) {
  const order = await this.orderService.findById(id);

  if (!order) {
    throw new NotFoundException('Order not found');
  }

  // Verify ownership
  if (order.userId !== user.id && !user.roles.includes(Role.ADMIN)) {
    throw new ForbiddenException('Access denied');
  }

  return order;
}
```

### 2.3 Field-Level Authorization

**Search:**
```
Grep: @Exclude|@Expose|select|omit|pick|sensitive
```

**Check for:**
- [ ] Sensitive fields excluded from responses
- [ ] Different response shapes per role
- [ ] Password never in response
- [ ] Internal fields hidden

**Secure pattern:**
```typescript
// GOOD: Field exclusion
class UserResponseDto {
  @Expose()
  id: string;

  @Expose()
  email: string;

  @Expose()
  firstName: string;

  @Exclude()
  password: string;  // Never exposed

  @Exclude()
  @Transform(({ obj, options }) =>
    options.groups?.includes('admin') ? obj.internalNotes : undefined
  )
  internalNotes: string;  // Only for admins
}
```

---

## 3. Rate Limiting

### 3.1 Global Rate Limiting

**Search:**
```
Grep: rateLimit|throttle|ThrottlerModule|express-rate-limit|slowDown|limiter
```

**Check for:**
- [ ] Rate limiting configured
- [ ] Reasonable limits (100-1000 req/min)
- [ ] Per-IP or per-user limiting
- [ ] Rate limit headers in response

**Vulnerable pattern:**
```typescript
// BAD: No rate limiting
const app = express();
app.use('/api', apiRoutes);
```

**Secure pattern (Express):**
```typescript
import rateLimit from 'express-rate-limit';

const limiter = rateLimit({
  windowMs: 60 * 1000, // 1 minute
  max: 100, // 100 requests per minute
  standardHeaders: true, // Return rate limit info in headers
  legacyHeaders: false,
  message: {
    error: 'Too many requests',
    retryAfter: 60,
  },
  keyGenerator: (req) => req.user?.id || req.ip, // Per-user or per-IP
});

app.use('/api', limiter);
```

**Secure pattern (NestJS):**
```typescript
@Module({
  imports: [
    ThrottlerModule.forRoot([{
      ttl: 60000,
      limit: 100,
    }]),
  ],
  providers: [
    { provide: APP_GUARD, useClass: ThrottlerGuard },
  ],
})
export class AppModule {}
```

### 3.2 Endpoint-Specific Limits

**Check for:**
- [ ] Stricter limits on auth endpoints (5-10/min)
- [ ] Stricter limits on sensitive operations
- [ ] Higher limits for read operations

**Secure pattern:**
```typescript
// GOOD: Stricter limits on sensitive endpoints
@Throttle({ default: { limit: 5, ttl: 60000 } })
@Post('auth/login')
login() { ... }

@Throttle({ default: { limit: 3, ttl: 60000 } })
@Post('auth/password-reset')
resetPassword() { ... }

@Throttle({ default: { limit: 3, ttl: 60000 } })
@Post('auth/register')
register() { ... }
```

---

## 4. Input Validation

### 4.1 Request Body Validation

**Search:**
```
Grep: @Body|@IsString|@IsEmail|@MinLength|ValidationPipe|validate|Joi|zod|yup|class-validator
```

**Check for:**
- [ ] All inputs validated
- [ ] Type checking
- [ ] Length limits
- [ ] Format validation (email, URL, etc.)
- [ ] Whitelist mode enabled

**Vulnerable pattern:**
```typescript
// BAD: No validation
@Post('users')
create(@Body() body: any) {
  return this.userService.create(body);
}
```

**Secure pattern:**
```typescript
// GOOD: Strict validation
class CreateUserDto {
  @IsEmail()
  @MaxLength(255)
  email: string;

  @IsString()
  @MinLength(8)
  @MaxLength(128)
  @Matches(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/)
  password: string;

  @IsString()
  @MinLength(1)
  @MaxLength(50)
  firstName: string;

  @IsOptional()
  @IsString()
  @MaxLength(50)
  lastName?: string;
}

// Enable whitelist mode
app.useGlobalPipes(new ValidationPipe({
  whitelist: true,
  forbidNonWhitelisted: true,
  transform: true,
}));
```

### 4.2 Query Parameter Validation

**Search:**
```
Grep: @Query|req\.query|request\.query
```

**Check for:**
- [ ] Query params validated
- [ ] Type coercion safe
- [ ] Pagination limits enforced
- [ ] No SQL/NoSQL injection via params

**Secure pattern:**
```typescript
class ListUsersQuery {
  @IsOptional()
  @IsInt()
  @Min(1)
  @Max(100)
  @Transform(({ value }) => parseInt(value, 10))
  limit?: number = 20;

  @IsOptional()
  @IsInt()
  @Min(1)
  @Transform(({ value }) => parseInt(value, 10))
  page?: number = 1;

  @IsOptional()
  @IsEnum(UserStatus)
  status?: UserStatus;
}
```

### 4.3 Path Parameter Validation

**Search:**
```
Grep: @Param|:id|req\.params
```

**Check for:**
- [ ] ID format validated (UUID, ObjectId, etc.)
- [ ] Numeric IDs parsed safely

**Secure pattern:**
```typescript
// GOOD: UUID validation
@Get('users/:id')
getUser(@Param('id', ParseUUIDPipe) id: string) {
  return this.userService.findById(id);
}

// GOOD: Custom validation
const uuidRegex = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;
if (!uuidRegex.test(id)) {
  throw new BadRequestException('Invalid ID format');
}
```

---

## 5. Output Sanitization

### 5.1 Response Data Filtering

**Search:**
```
Grep: select|projection|toJSON|serialize|@Exclude|@Expose
```

**Check for:**
- [ ] Internal fields not exposed
- [ ] Passwords never in response
- [ ] Sensitive data masked
- [ ] Consistent response transformation

**Vulnerable pattern:**
```typescript
// BAD: Exposing all fields
@Get('users/:id')
async getUser(@Param('id') id: string) {
  return this.userService.findById(id); // Includes password, internal fields
}
```

**Secure pattern:**
```typescript
// GOOD: Explicit field selection
@Get('users/:id')
async getUser(@Param('id') id: string) {
  const user = await this.userService.findById(id);
  return {
    id: user.id,
    email: user.email,
    firstName: user.firstName,
    lastName: user.lastName,
    createdAt: user.createdAt,
  };
}

// Or use transformation
return plainToInstance(UserResponseDto, user, {
  excludeExtraneousValues: true,
});
```

### 5.2 Error Message Sanitization

**Search:**
```
Grep: catch|error|exception|throw|res\.status\(5
```

**Check for:**
- [ ] No stack traces in production
- [ ] No internal paths exposed
- [ ] No database details in errors
- [ ] Generic messages for 500 errors

**Vulnerable pattern:**
```typescript
// BAD: Exposing internal details
app.use((err, req, res, next) => {
  res.status(500).json({
    error: err.message,
    stack: err.stack,
    query: err.query, // SQL query exposed!
  });
});
```

**Secure pattern:**
```typescript
// GOOD: Safe error handling
app.use((err, req, res, next) => {
  // Log full error internally
  console.error({
    error: err.message,
    stack: err.stack,
    requestId: req.id,
  });

  // Return sanitized error
  if (err instanceof ValidationError) {
    return res.status(400).json({
      error: 'Validation failed',
      details: err.details,
    });
  }

  if (err instanceof UnauthorizedError) {
    return res.status(401).json({
      error: 'Authentication required',
    });
  }

  // Generic error for unexpected issues
  res.status(500).json({
    error: 'An unexpected error occurred',
    requestId: req.id,
  });
});
```

---

## 6. CORS Configuration

### 6.1 CORS Settings

**Search:**
```
Grep: cors|Access-Control|allowedOrigins|origin.*\*
```

**Check for:**
- [ ] CORS configured for API
- [ ] No wildcard (*) in production for credentialed requests
- [ ] Allowed origins whitelisted
- [ ] Credentials handling correct

**Vulnerable pattern:**
```typescript
// BAD: Allow all origins with credentials
app.use(cors({
  origin: '*',
  credentials: true, // Dangerous with wildcard!
}));

// BAD: Reflecting origin header
app.use(cors({
  origin: (origin, callback) => callback(null, origin),
  credentials: true,
}));
```

**Secure pattern:**
```typescript
// GOOD: Whitelist specific origins
const allowedOrigins = [
  'https://app.example.com',
  'https://admin.example.com',
];

if (process.env.NODE_ENV === 'development') {
  allowedOrigins.push('http://localhost:3000');
}

app.use(cors({
  origin: (origin, callback) => {
    if (!origin || allowedOrigins.includes(origin)) {
      callback(null, true);
    } else {
      callback(new Error('Not allowed by CORS'));
    }
  },
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  exposedHeaders: ['X-Request-Id', 'X-RateLimit-Remaining'],
  maxAge: 86400, // 24 hours
}));
```

---

## 7. Sensitive Data in URLs

### 7.1 URL Parameter Exposure

**Search:**
```
Grep: token=|password=|secret=|key=|@Query.*token|@Query.*password
```

**Check for:**
- [ ] No tokens in query parameters
- [ ] No passwords in URLs
- [ ] No API keys in URLs
- [ ] Sensitive data in request body or headers

**Vulnerable patterns:**
```typescript
// BAD: Token in URL (logged in access logs!)
app.get('/verify?token=abc123', ...);
app.get('/reset-password?token=abc123', ...);

// BAD: API key in query string
fetch('/api/data?apiKey=secret123');
```

**Secure patterns:**
```typescript
// GOOD: Token in body
app.post('/verify', (req, res) => {
  const { token } = req.body;
  // ...
});

// GOOD: API key in header
fetch('/api/data', {
  headers: { 'X-API-Key': 'secret123' }
});

// GOOD: Short-lived tokens if URL required
// Token expires in 5 minutes, single use
app.get('/download/:token', async (req, res) => {
  const record = await DownloadToken.findOneAndDelete({
    token: req.params.token,
    expiresAt: { $gt: new Date() },
  });
  // ...
});
```

---

## 8. Security Headers

### 8.1 HTTP Security Headers

**Search:**
```
Grep: helmet|X-Frame-Options|X-Content-Type|Content-Security-Policy|Strict-Transport
```

**Check for:**
- [ ] Security headers middleware
- [ ] X-Content-Type-Options: nosniff
- [ ] X-Frame-Options: DENY
- [ ] Strict-Transport-Security
- [ ] Content-Security-Policy (if serving HTML)

**Secure pattern:**
```typescript
import helmet from 'helmet';

app.use(helmet({
  contentSecurityPolicy: false, // Disable for APIs
  crossOriginEmbedderPolicy: false,
  crossOriginResourcePolicy: { policy: 'cross-origin' },
}));

// Or manual headers
app.use((req, res, next) => {
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('X-XSS-Protection', '0'); // Disabled, use CSP instead
  res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
  res.setHeader('Cache-Control', 'no-store');
  res.setHeader('Pragma', 'no-cache');
  next();
});
```

---

## 9. OAuth Implementation

### 9.1 OAuth 2.0 Security

**Search:**
```
Grep: oauth|OAuth|client_id|client_secret|redirect_uri|authorization_code|PKCE
```

**Check for:**
- [ ] PKCE for public clients
- [ ] State parameter validated
- [ ] Redirect URI whitelisted
- [ ] Short-lived authorization codes
- [ ] Refresh token rotation

**Vulnerable patterns:**
```typescript
// BAD: No state validation
app.get('/oauth/callback', (req, res) => {
  const { code } = req.query;
  // Exchange code for token - CSRF vulnerable!
});

// BAD: No redirect URI validation
app.get('/oauth/authorize', (req, res) => {
  const { redirect_uri } = req.query;
  // Accepting any redirect URI - open redirect!
});
```

**Secure pattern:**
```typescript
// GOOD: Full OAuth security
const ALLOWED_REDIRECT_URIS = [
  'https://app.example.com/callback',
  'https://mobile.example.com/callback',
];

app.get('/oauth/authorize', (req, res) => {
  const { redirect_uri, state, code_challenge, code_challenge_method } = req.query;

  // Validate redirect URI
  if (!ALLOWED_REDIRECT_URIS.includes(redirect_uri)) {
    return res.status(400).json({ error: 'Invalid redirect_uri' });
  }

  // Require PKCE for public clients
  if (!code_challenge) {
    return res.status(400).json({ error: 'PKCE required' });
  }

  // Store state for validation
  // ...
});

app.post('/oauth/token', (req, res) => {
  const { code, code_verifier, redirect_uri } = req.body;

  // Validate PKCE
  const storedChallenge = await getStoredChallenge(code);
  const verifierHash = crypto
    .createHash('sha256')
    .update(code_verifier)
    .digest('base64url');

  if (verifierHash !== storedChallenge) {
    return res.status(400).json({ error: 'Invalid code_verifier' });
  }

  // Issue tokens with rotation
  // ...
});
```

---

## 10. Framework-Specific Patterns

### Express.js (Node.js)
```typescript
app.use(helmet());
app.use(cors(corsOptions));
app.use(rateLimit(rateLimitOptions));
app.use(authMiddleware);
```

### NestJS (Node.js)
```typescript
@UseGuards(JwtAuthGuard, RolesGuard)
@UsePipes(ValidationPipe)
```

### FastAPI (Python)
```python
from fastapi import Depends, Security
from fastapi.security import OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

@app.get("/users/me")
async def read_users_me(token: str = Depends(oauth2_scheme)):
    ...
```

### Django REST Framework (Python)
```python
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework_simplejwt.authentication.JWTAuthentication',
    ],
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticated',
    ],
    'DEFAULT_THROTTLE_CLASSES': [
        'rest_framework.throttling.AnonRateThrottle',
        'rest_framework.throttling.UserRateThrottle',
    ],
    'DEFAULT_THROTTLE_RATES': {
        'anon': '100/hour',
        'user': '1000/hour',
    },
}
```

### Laravel (PHP)
```php
Route::middleware(['auth:sanctum', 'throttle:60,1'])->group(function () {
    Route::get('/user', [UserController::class, 'show']);
});
```

### Spring Boot (Java)
```java
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .cors().and()
            .csrf().disable()
            .authorizeRequests()
            .antMatchers("/api/auth/**").permitAll()
            .anyRequest().authenticated()
            .and()
            .oauth2ResourceServer().jwt();
    }
}
```

### Gin (Go)
```go
r := gin.Default()
r.Use(cors.Default())
r.Use(authMiddleware())
r.Use(rateLimiter())
```

---

## 11. Severity Classification

### Critical
- Missing authentication on protected endpoints
- Hardcoded secrets in code
- CORS wildcard with credentials
- No rate limiting on auth endpoints
- SQL/NoSQL injection possible
- Sensitive data in URLs

### High
- Weak JWT configuration (short secret, long expiry)
- Missing authorization checks (BOLA/IDOR)
- No input validation
- Stack traces in production
- API keys not hashed in storage

### Medium
- No rate limiting on general endpoints
- Missing security headers
- Verbose error messages
- No PKCE in OAuth
- Missing field-level authorization

### Low
- No rate limit headers in response
- Missing CORS preflight caching
- Generic 500 errors without request ID
- No refresh token rotation

### Info
- Consider implementing MFA
- Consider API versioning for security updates
- Consider audit logging

---

## 12. Output Format

For each finding:

```
FINDING: [API04] Title
SEVERITY: Critical|High|Medium|Low|Info
FILE: path/to/file.ts:lineNumber
ENDPOINT: METHOD /path (if applicable)
DESCRIPTION: Detailed explanation of the security issue
CODE:
```[language]
// Vulnerable code snippet
```
REMEDIATION: Step-by-step fix with secure code example
REFERENCE: https://owasp.org/API-Security/
```
