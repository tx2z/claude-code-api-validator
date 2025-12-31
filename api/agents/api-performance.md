---
description: "[Internal] API performance agent - use /api-validator instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# API Performance Agent (API05)

Validate API performance implementations for:
- Response payload size
- Caching headers (ETag, Cache-Control)
- Compression (gzip, brotli)
- Database query efficiency
- N+1 queries
- Batch endpoints availability
- Async operations
- Connection pooling
- Timeout configurations

---

## 1. Response Payload Size

### 1.1 Payload Optimization

**Search:**
```
Grep: res\.json|Response|JsonResponse|return.*\{|\.find\(|\.findAll
Glob: **/*.controller.ts, **/*.controller.js, **/routes/*.ts, **/views.py, **/*Controller.php
```

**Check for:**
- [ ] Only necessary fields returned
- [ ] Large collections paginated
- [ ] Nested objects limited
- [ ] No binary data in JSON
- [ ] Sparse fieldsets supported

**Vulnerable pattern:**
```typescript
// BAD: Returning all fields including relations
@Get('users/:id')
async getUser(@Param('id') id: string) {
  return this.userRepository.findOne({
    where: { id },
    relations: ['orders', 'orders.items', 'orders.items.product', 'addresses', 'preferences'],
  });
  // Returns massive nested payload!
}

// BAD: No pagination on large collection
@Get('products')
async getProducts() {
  return this.productRepository.find(); // Could return thousands!
}
```

**Secure pattern:**
```typescript
// GOOD: Selective fields and controlled relations
@Get('users/:id')
async getUser(
  @Param('id') id: string,
  @Query('include') include?: string
) {
  const allowedIncludes = ['orders', 'addresses'];
  const relations = include
    ?.split(',')
    .filter(r => allowedIncludes.includes(r)) || [];

  const user = await this.userRepository.findOne({
    where: { id },
    select: ['id', 'email', 'firstName', 'lastName', 'createdAt'],
    relations,
  });

  return user;
}

// GOOD: Sparse fieldsets (JSON:API style)
@Get('users')
async getUsers(@Query('fields') fields?: string) {
  const allowedFields = ['id', 'email', 'firstName', 'lastName', 'createdAt'];
  const selectedFields = fields
    ?.split(',')
    .filter(f => allowedFields.includes(f)) || allowedFields;

  return this.userRepository.find({
    select: selectedFields as any,
    take: 20,
  });
}
```

### 1.2 Response Size Limits

**Search:**
```
Grep: MAX_.*SIZE|maxSize|limit|take\(|\.limit\(
```

**Check for:**
- [ ] Maximum items per request defined
- [ ] Maximum response size enforced
- [ ] Chunked responses for large data

**Secure pattern:**
```typescript
// GOOD: Enforce limits
const MAX_ITEMS = 100;
const MAX_RESPONSE_SIZE = 10 * 1024 * 1024; // 10MB

@Get('products')
async getProducts(@Query('limit') limit: number = 20) {
  const safeLimit = Math.min(limit, MAX_ITEMS);
  return this.productRepository.find({ take: safeLimit });
}
```

---

## 2. Caching Headers

### 2.1 Cache-Control Headers

**Search:**
```
Grep: Cache-Control|max-age|no-cache|no-store|private|public|must-revalidate|setHeader.*cache
```

**Check for:**
- [ ] Cache-Control set on GET responses
- [ ] Appropriate max-age values
- [ ] Private vs public distinction
- [ ] Sensitive data marked no-store

**Vulnerable pattern:**
```typescript
// BAD: No caching headers
@Get('products/:id')
async getProduct(@Param('id') id: string) {
  return this.productService.findById(id);
}

// BAD: Caching sensitive data
@Get('users/me')
async getMe(@CurrentUser() user: User) {
  res.setHeader('Cache-Control', 'public, max-age=3600'); // Wrong!
  return user;
}
```

**Secure pattern:**
```typescript
// GOOD: Appropriate caching for public data
@Get('products/:id')
async getProduct(@Param('id') id: string, @Res() res: Response) {
  const product = await this.productService.findById(id);

  res.setHeader('Cache-Control', 'public, max-age=300'); // 5 minutes
  return res.json(product);
}

// GOOD: No caching for user-specific data
@Get('users/me')
async getMe(@CurrentUser() user: User, @Res() res: Response) {
  res.setHeader('Cache-Control', 'private, no-store');
  return res.json(user);
}

// GOOD: Middleware for caching
const cacheControl = (options: { maxAge?: number; private?: boolean }) => {
  return (req, res, next) => {
    if (req.method === 'GET') {
      const visibility = options.private ? 'private' : 'public';
      const maxAge = options.maxAge || 0;
      res.setHeader('Cache-Control', `${visibility}, max-age=${maxAge}`);
    }
    next();
  };
};

app.get('/products', cacheControl({ maxAge: 300 }), getProducts);
app.get('/users/me', cacheControl({ private: true, maxAge: 0 }), getMe);
```

### 2.2 ETag Implementation

**Search:**
```
Grep: ETag|etag|If-None-Match|If-Match|304
```

**Check for:**
- [ ] ETag headers on responses
- [ ] If-None-Match handling (304)
- [ ] Weak vs strong ETags
- [ ] ETag validation on updates (If-Match)

**Secure pattern:**
```typescript
import { createHash } from 'crypto';

// GOOD: ETag implementation
@Get('products/:id')
async getProduct(
  @Param('id') id: string,
  @Headers('if-none-match') ifNoneMatch: string,
  @Res() res: Response
) {
  const product = await this.productService.findById(id);

  // Generate ETag from content
  const etag = `"${createHash('md5')
    .update(JSON.stringify(product))
    .digest('hex')}"`;

  // Check if client has current version
  if (ifNoneMatch === etag) {
    return res.status(304).end();
  }

  res.setHeader('ETag', etag);
  res.setHeader('Cache-Control', 'public, max-age=60');
  return res.json(product);
}

// GOOD: Optimistic concurrency with ETag
@Put('products/:id')
async updateProduct(
  @Param('id') id: string,
  @Headers('if-match') ifMatch: string,
  @Body() dto: UpdateProductDto,
  @Res() res: Response
) {
  const product = await this.productService.findById(id);

  const currentEtag = `"${createHash('md5')
    .update(JSON.stringify(product))
    .digest('hex')}"`;

  if (ifMatch && ifMatch !== currentEtag) {
    return res.status(412).json({
      error: 'Precondition Failed',
      message: 'Resource has been modified',
    });
  }

  const updated = await this.productService.update(id, dto);
  return res.json(updated);
}
```

### 2.3 Last-Modified Headers

**Search:**
```
Grep: Last-Modified|If-Modified-Since|updatedAt|modifiedAt
```

**Check for:**
- [ ] Last-Modified on responses with timestamps
- [ ] If-Modified-Since handling
- [ ] Combined with ETag for robustness

**Secure pattern:**
```typescript
@Get('articles/:id')
async getArticle(
  @Param('id') id: string,
  @Headers('if-modified-since') ifModifiedSince: string,
  @Res() res: Response
) {
  const article = await this.articleService.findById(id);
  const lastModified = article.updatedAt.toUTCString();

  if (ifModifiedSince === lastModified) {
    return res.status(304).end();
  }

  res.setHeader('Last-Modified', lastModified);
  return res.json(article);
}
```

---

## 3. Compression

### 3.1 Response Compression

**Search:**
```
Grep: compression|gzip|brotli|deflate|Accept-Encoding|Content-Encoding
```

**Check for:**
- [ ] Compression middleware enabled
- [ ] Appropriate compression level
- [ ] Minimum size threshold
- [ ] Excluded content types (images, already compressed)

**Vulnerable pattern:**
```typescript
// BAD: No compression
const app = express();
app.use(express.json());
// Missing compression!
```

**Secure pattern (Express):**
```typescript
import compression from 'compression';

// GOOD: Compression enabled
app.use(compression({
  level: 6, // Balance between speed and compression
  threshold: 1024, // Only compress > 1KB
  filter: (req, res) => {
    // Don't compress if already compressed
    if (req.headers['x-no-compression']) {
      return false;
    }
    return compression.filter(req, res);
  },
}));
```

**Secure pattern (NestJS):**
```typescript
import * as compression from 'compression';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.use(compression());
  await app.listen(3000);
}
```

**Secure pattern (FastAPI):**
```python
from fastapi import FastAPI
from fastapi.middleware.gzip import GZipMiddleware

app = FastAPI()
app.add_middleware(GZipMiddleware, minimum_size=1000)
```

---

## 4. Database Query Efficiency

### 4.1 N+1 Query Detection

**Search:**
```
Grep: \.find\(|\.findOne|forEach.*await|map.*await|\.map\(async|Promise\.all.*map
Glob: **/*.service.ts, **/*.repository.ts, **/services/*.py
```

**Check for:**
- [ ] No queries inside loops
- [ ] Relations loaded efficiently
- [ ] DataLoader pattern for GraphQL
- [ ] Batch queries preferred

**Vulnerable pattern:**
```typescript
// BAD: N+1 query problem
async getUsersWithOrders() {
  const users = await this.userRepository.find();

  // N additional queries!
  for (const user of users) {
    user.orders = await this.orderRepository.find({
      where: { userId: user.id },
    });
  }

  return users;
}

// BAD: Promise.all with individual queries
async getOrderTotals(orderIds: string[]) {
  return Promise.all(
    orderIds.map(id => this.orderRepository.findOne({ where: { id } }))
  );
}
```

**Secure pattern:**
```typescript
// GOOD: Eager loading relations
async getUsersWithOrders() {
  return this.userRepository.find({
    relations: ['orders'],
  });
}

// GOOD: Batch query
async getOrderTotals(orderIds: string[]) {
  return this.orderRepository.find({
    where: { id: In(orderIds) },
  });
}

// GOOD: Query builder with join
async getUsersWithOrderCount() {
  return this.userRepository
    .createQueryBuilder('user')
    .leftJoin('user.orders', 'order')
    .addSelect('COUNT(order.id)', 'orderCount')
    .groupBy('user.id')
    .getRawMany();
}
```

### 4.2 Query Optimization

**Search:**
```
Grep: select\(|\.select|projection|addSelect|\.only\(|\.values\(
```

**Check for:**
- [ ] Only required fields selected
- [ ] Indexes used for filtered fields
- [ ] Limit applied before loading
- [ ] Explain/analyze used for complex queries

**Secure pattern:**
```typescript
// GOOD: Select only needed fields
const users = await this.userRepository.find({
  select: ['id', 'email', 'firstName'],
  where: { status: 'active' },
  take: 20,
});

// GOOD: Index hints for complex queries
const results = await this.productRepository
  .createQueryBuilder('product')
  .where('product.categoryId = :categoryId', { categoryId })
  .andWhere('product.price BETWEEN :min AND :max', { min, max })
  .orderBy('product.createdAt', 'DESC')
  .take(20)
  .useIndex('idx_product_category_price')
  .getMany();
```

### 4.3 Pagination at Database Level

**Search:**
```
Grep: skip|offset|take|limit|OFFSET|LIMIT
```

**Check for:**
- [ ] Pagination done at database level
- [ ] Cursor-based for large datasets
- [ ] Avoid high offsets

**Vulnerable pattern:**
```typescript
// BAD: Fetch all then slice
async getUsers(page: number, limit: number) {
  const allUsers = await this.userRepository.find();
  return allUsers.slice((page - 1) * limit, page * limit);
}
```

**Secure pattern:**
```typescript
// GOOD: Database-level pagination
async getUsers(page: number, limit: number) {
  return this.userRepository.find({
    skip: (page - 1) * limit,
    take: limit,
  });
}

// GOOD: Cursor-based for large datasets
async getUsers(cursor?: string, limit: number = 20) {
  const query = this.userRepository.createQueryBuilder('user');

  if (cursor) {
    query.where('user.id > :cursor', { cursor });
  }

  return query
    .orderBy('user.id', 'ASC')
    .take(limit + 1) // Fetch one extra to check hasMore
    .getMany();
}
```

---

## 5. Batch Endpoints

### 5.1 Batch Operations

**Search:**
```
Grep: batch|bulk|many|multiple|ids\[\]|\[\].*ids
```

**Check for:**
- [ ] Batch GET for multiple resources
- [ ] Batch create/update operations
- [ ] Reasonable batch size limits
- [ ] Partial success handling

**Vulnerable pattern:**
```typescript
// BAD: No batch endpoint, requires N requests
// Client must call GET /users/:id N times
```

**Secure pattern:**
```typescript
// GOOD: Batch GET endpoint
@Get('users/batch')
async getBatch(@Query('ids') ids: string) {
  const idArray = ids.split(',').slice(0, 100); // Limit batch size
  return this.userRepository.find({
    where: { id: In(idArray) },
  });
}

// GOOD: Batch create
@Post('users/batch')
async createBatch(@Body() dto: CreateUsersBatchDto) {
  if (dto.users.length > 100) {
    throw new BadRequestException('Maximum 100 users per batch');
  }

  const results = [];
  const errors = [];

  for (const userData of dto.users) {
    try {
      const user = await this.userService.create(userData);
      results.push({ success: true, data: user });
    } catch (error) {
      errors.push({ success: false, error: error.message, data: userData });
    }
  }

  return { results, errors };
}

// GOOD: Bulk update
@Patch('users/batch')
async updateBatch(@Body() dto: UpdateUsersBatchDto) {
  const updates = dto.users.map(u => ({
    updateOne: {
      filter: { _id: u.id },
      update: { $set: u.data },
    },
  }));

  return this.userModel.bulkWrite(updates);
}
```

---

## 6. Async Operations

### 6.1 Long-Running Operations

**Search:**
```
Grep: async|queue|job|worker|Bull|Agenda|background|setTimeout|setImmediate
```

**Check for:**
- [ ] Long operations async (> 10s)
- [ ] Status endpoint for tracking
- [ ] Webhooks for completion
- [ ] 202 Accepted response

**Vulnerable pattern:**
```typescript
// BAD: Blocking request for long operation
@Post('reports/generate')
async generateReport(@Body() dto: ReportDto) {
  // Takes 5 minutes, blocks request
  const report = await this.reportService.generate(dto);
  return report;
}
```

**Secure pattern:**
```typescript
// GOOD: Async operation with status tracking
@Post('reports/generate')
async generateReport(@Body() dto: ReportDto) {
  const job = await this.reportQueue.add('generate', dto);

  return {
    jobId: job.id,
    status: 'processing',
    statusUrl: `/reports/status/${job.id}`,
  };
}

@Get('reports/status/:jobId')
async getReportStatus(@Param('jobId') jobId: string) {
  const job = await this.reportQueue.getJob(jobId);

  if (!job) {
    throw new NotFoundException('Job not found');
  }

  const state = await job.getState();
  const progress = job.progress();

  if (state === 'completed') {
    return {
      status: 'completed',
      downloadUrl: `/reports/download/${job.id}`,
    };
  }

  return {
    status: state,
    progress,
  };
}
```

### 6.2 Request Timeouts

**Search:**
```
Grep: timeout|setTimeout|deadline|AbortController|signal
```

**Check for:**
- [ ] Request timeout configured
- [ ] Database query timeout
- [ ] External API timeout
- [ ] Graceful timeout handling

**Secure pattern:**
```typescript
// GOOD: Timeout configuration
const httpClient = axios.create({
  timeout: 30000, // 30 seconds
});

// GOOD: AbortController for cancellation
@Get('data')
async getData(@Req() req: Request) {
  const controller = new AbortController();
  const timeout = setTimeout(() => controller.abort(), 30000);

  req.on('close', () => {
    controller.abort();
    clearTimeout(timeout);
  });

  try {
    const data = await fetchExternalData({ signal: controller.signal });
    return data;
  } catch (error) {
    if (error.name === 'AbortError') {
      throw new RequestTimeoutException();
    }
    throw error;
  }
}

// GOOD: Database timeout
const result = await this.dataSource.query(
  'SELECT * FROM large_table WHERE condition = $1',
  [value],
  { timeout: 30000 }
);
```

---

## 7. Connection Pooling

### 7.1 Database Connection Pools

**Search:**
```
Grep: pool|poolSize|connectionLimit|maxConnections|min.*pool|max.*pool
```

**Check for:**
- [ ] Connection pooling enabled
- [ ] Appropriate pool size
- [ ] Connection timeout configured
- [ ] Idle connection handling

**Vulnerable pattern:**
```typescript
// BAD: New connection per request
async getData() {
  const connection = await mysql.createConnection(config);
  const result = await connection.query('SELECT * FROM users');
  await connection.end();
  return result;
}
```

**Secure pattern:**
```typescript
// GOOD: Connection pool configuration
// TypeORM
const dataSource = new DataSource({
  type: 'postgres',
  host: 'localhost',
  database: 'mydb',
  extra: {
    max: 20, // Maximum pool size
    min: 5,  // Minimum pool size
    idleTimeoutMillis: 30000,
    connectionTimeoutMillis: 5000,
  },
});

// Prisma
const prisma = new PrismaClient({
  datasources: {
    db: {
      url: `${DATABASE_URL}?connection_limit=20&pool_timeout=30`,
    },
  },
});

// MongoDB
const client = new MongoClient(uri, {
  maxPoolSize: 50,
  minPoolSize: 10,
  maxIdleTimeMS: 30000,
  waitQueueTimeoutMS: 5000,
});
```

### 7.2 HTTP Client Pooling

**Search:**
```
Grep: keepAlive|Agent|maxSockets|httpAgent
```

**Check for:**
- [ ] HTTP keep-alive enabled
- [ ] Connection reuse
- [ ] Socket limits configured

**Secure pattern:**
```typescript
import { Agent } from 'http';
import axios from 'axios';

// GOOD: HTTP agent with keep-alive
const httpAgent = new Agent({
  keepAlive: true,
  maxSockets: 50,
  maxFreeSockets: 10,
  timeout: 60000,
});

const client = axios.create({
  httpAgent,
  timeout: 30000,
});
```

---

## 8. Response Streaming

### 8.1 Large Data Streaming

**Search:**
```
Grep: stream|pipe|createReadStream|Transform|Readable|chunk
```

**Check for:**
- [ ] Large files streamed (not buffered)
- [ ] Pagination for large datasets
- [ ] Server-Sent Events for real-time
- [ ] Chunked transfer encoding

**Secure pattern:**
```typescript
// GOOD: Stream large files
@Get('exports/:id')
async downloadExport(@Param('id') id: string, @Res() res: Response) {
  const filePath = await this.exportService.getFilePath(id);

  res.setHeader('Content-Type', 'application/octet-stream');
  res.setHeader('Transfer-Encoding', 'chunked');

  const stream = createReadStream(filePath);
  stream.pipe(res);
}

// GOOD: Stream large query results
@Get('reports/large')
async getLargeReport(@Res() res: Response) {
  res.setHeader('Content-Type', 'application/json');
  res.write('[');

  let first = true;
  const cursor = this.reportRepository.createQueryBuilder('report').stream();

  for await (const row of cursor) {
    if (!first) res.write(',');
    res.write(JSON.stringify(row));
    first = false;
  }

  res.write(']');
  res.end();
}
```

---

## 9. Framework-Specific Patterns

### Express.js
```typescript
import compression from 'compression';
import etag from 'etag';

app.use(compression());
app.set('etag', 'strong');
```

### NestJS
```typescript
@Module({
  imports: [
    CacheModule.register({
      ttl: 300,
      max: 100,
    }),
  ],
})
export class AppModule {}
```

### FastAPI (Python)
```python
from fastapi import FastAPI
from fastapi.middleware.gzip import GZipMiddleware
from cachetools import TTLCache

app = FastAPI()
app.add_middleware(GZipMiddleware, minimum_size=1000)
cache = TTLCache(maxsize=100, ttl=300)
```

### Django REST Framework
```python
REST_FRAMEWORK = {
    'DEFAULT_RENDERER_CLASSES': [
        'rest_framework.renderers.JSONRenderer',
    ],
    'DEFAULT_THROTTLE_RATES': {
        'user': '1000/hour',
    },
}

# Database connection pooling
DATABASES = {
    'default': {
        'CONN_MAX_AGE': 60,
    }
}
```

### Spring Boot (Java)
```java
@Configuration
public class CacheConfig {
    @Bean
    public CacheManager cacheManager() {
        return new ConcurrentMapCacheManager("products", "users");
    }
}

// application.yml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      idle-timeout: 30000
```

### Gin (Go)
```go
import "github.com/gin-contrib/gzip"

r := gin.Default()
r.Use(gzip.Gzip(gzip.DefaultCompression))
```

---

## 10. Severity Classification

### Critical
- N+1 queries on unbounded collections
- No pagination on large datasets
- Blocking operations > 60 seconds
- Memory leaks from unbounded buffers

### High
- No database connection pooling
- Missing compression on large responses
- No query limits/timeouts
- Fetching all fields when few needed

### Medium
- No caching headers on cacheable content
- No ETag support
- No batch endpoints
- Suboptimal page sizes

### Low
- Missing Last-Modified headers
- No chunked encoding for streams
- Default compression levels
- No cursor-based pagination

### Info
- Could use Redis for caching
- Could implement request coalescing
- Could add response time headers
- Could use CDN for static content

---

## 11. Output Format

For each finding:

```
FINDING: [API05] Title
SEVERITY: Critical|High|Medium|Low|Info
FILE: path/to/file.ts:lineNumber
ENDPOINT: METHOD /path (if applicable)
DESCRIPTION: Detailed explanation of the performance issue
CODE:
```[language]
// Problematic code snippet
```
IMPACT: Expected performance impact (latency, throughput, resource usage)
REMEDIATION: Step-by-step fix with optimized code example
REFERENCE: https://web.dev/performance/
```
