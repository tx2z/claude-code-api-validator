---
description: "[Internal] GraphQL best practices agent - use /api-validator instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# GraphQL Best Practices Agent (API02)

Validate GraphQL API implementations against best practices for:
- Schema design
- Query complexity limits
- N+1 query detection
- Mutation patterns
- Error handling
- Pagination (cursor vs offset)
- Naming conventions
- Deprecation handling
- Subscription patterns
- Federation readiness

---

## 1. Schema Design

### 1.1 Type Definitions

**Search:**
```
Glob: **/schema.graphql, **/*.graphql, **/*.gql, **/typeDefs.ts, **/typeDefs.js
Grep: type\s+\w+|input\s+\w+|interface\s+\w+|enum\s+\w+
```

**Check for:**
- [ ] Types use PascalCase (User, OrderItem)
- [ ] Fields use camelCase (firstName, createdAt)
- [ ] ID fields are non-nullable
- [ ] Descriptions provided for types and fields
- [ ] Nullable fields are intentional

**Vulnerable pattern:**
```graphql
# BAD: Poor type design
type user {                    # Should be PascalCase
  ID: ID                       # Nullable ID
  first_name: String           # Should be camelCase
  user_orders: [order]         # Missing descriptions
}
```

**Secure pattern:**
```graphql
# GOOD: Well-designed type
"""
Represents a user in the system.
"""
type User {
  "Unique identifier for the user"
  id: ID!

  "User's first name"
  firstName: String!

  "User's email address (unique)"
  email: String!

  "Orders placed by this user"
  orders(first: Int, after: String): OrderConnection!

  "When the user was created"
  createdAt: DateTime!
}
```

### 1.2 Input Types

**Search:**
```
Grep: input\s+\w+Input|input\s+Create|input\s+Update
```

**Check for:**
- [ ] Input types named with Input suffix
- [ ] Create/Update input types separated
- [ ] Required fields marked non-nullable
- [ ] Validation constraints documented

**Secure pattern:**
```graphql
"""
Input for creating a new user.
"""
input CreateUserInput {
  "User's email (must be unique)"
  email: String!

  "User's password (min 8 characters)"
  password: String!

  "User's first name"
  firstName: String!

  "User's last name (optional)"
  lastName: String
}

"""
Input for updating an existing user.
"""
input UpdateUserInput {
  "User's first name"
  firstName: String

  "User's last name"
  lastName: String

  "User's email (must be unique if provided)"
  email: String
}
```

### 1.3 Interfaces and Unions

**Search:**
```
Grep: interface\s+\w+|union\s+\w+
```

**Check for:**
- [ ] Common fields extracted to interfaces
- [ ] Unions used for polymorphic relationships
- [ ] __typename included in union queries

**Secure pattern:**
```graphql
interface Node {
  id: ID!
}

interface Timestamped {
  createdAt: DateTime!
  updatedAt: DateTime
}

type User implements Node & Timestamped {
  id: ID!
  email: String!
  createdAt: DateTime!
  updatedAt: DateTime
}

union SearchResult = User | Product | Order

type Query {
  search(query: String!): [SearchResult!]!
}
```

### 1.4 Enums

**Search:**
```
Grep: enum\s+\w+
```

**Check for:**
- [ ] Enums use SCREAMING_SNAKE_CASE values
- [ ] Enums have descriptions
- [ ] Enums are used instead of magic strings

**Secure pattern:**
```graphql
"""
User account status.
"""
enum UserStatus {
  "Account is active and can log in"
  ACTIVE

  "Account is pending email verification"
  PENDING_VERIFICATION

  "Account has been suspended"
  SUSPENDED

  "Account has been deleted"
  DELETED
}
```

---

## 2. Query Complexity Limits

### 2.1 Depth Limiting

**Search:**
```
Grep: depthLimit|maxDepth|queryDepth|depth-limit
Glob: **/*.ts, **/*.js, **/server.*, **/app.*
```

**Check for:**
- [ ] Query depth limit configured (recommended: 7-10)
- [ ] Depth limit applied globally
- [ ] Error message for exceeded depth

**Vulnerable pattern (Node.js):**
```typescript
// BAD: No depth limiting
const server = new ApolloServer({
  typeDefs,
  resolvers,
  // Missing depth limit
});
```

**Secure pattern (Apollo Server):**
```typescript
import depthLimit from 'graphql-depth-limit';

const server = new ApolloServer({
  typeDefs,
  resolvers,
  validationRules: [depthLimit(10)],
});
```

**Secure pattern (graphql-yoga):**
```typescript
import { useDepthLimit } from '@envelop/depth-limit';

const yoga = createYoga({
  plugins: [useDepthLimit({ maxDepth: 10 })],
});
```

### 2.2 Complexity Analysis

**Search:**
```
Grep: complexity|cost|costLimit|queryComplexity|fieldCost
```

**Check for:**
- [ ] Query complexity analysis enabled
- [ ] Field-level cost assignments
- [ ] Maximum complexity limit set
- [ ] List multipliers applied

**Secure pattern:**
```typescript
import { createComplexityRule, simpleEstimator, fieldExtensionsEstimator } from 'graphql-query-complexity';

const complexityRule = createComplexityRule({
  maximumComplexity: 1000,
  estimators: [
    fieldExtensionsEstimator(),
    simpleEstimator({ defaultComplexity: 1 }),
  ],
  onComplete: (complexity) => {
    console.log('Query complexity:', complexity);
  },
});

// Schema with complexity hints
const typeDefs = gql`
  type Query {
    users(first: Int = 10): [User!]! @complexity(value: 1, multipliers: ["first"])
    user(id: ID!): User @complexity(value: 1)
  }
`;
```

### 2.3 Rate Limiting

**Search:**
```
Grep: rateLimit|throttle|rateLimiter|@rateLimit
```

**Check for:**
- [ ] Rate limiting on mutations
- [ ] Per-user rate limits
- [ ] Per-IP rate limits as fallback
- [ ] Complexity-based rate limiting

**Secure pattern:**
```typescript
import { rateLimitDirective } from 'graphql-rate-limit';

const { rateLimitDirectiveTypeDefs, rateLimitDirectiveTransformer } =
  rateLimitDirective();

const typeDefs = gql`
  ${rateLimitDirectiveTypeDefs}

  type Mutation {
    createUser(input: CreateUserInput!): User!
      @rateLimit(limit: 5, duration: 60)  # 5 per minute

    login(email: String!, password: String!): AuthPayload!
      @rateLimit(limit: 10, duration: 60)  # 10 per minute
  }
`;
```

---

## 3. N+1 Query Detection

### 3.1 DataLoader Usage

**Search:**
```
Grep: DataLoader|dataloader|batchLoad|batch.*load
Glob: **/*.loader.ts, **/*.loader.js, **/loaders/*.ts
```

**Check for:**
- [ ] DataLoader used for relationship fields
- [ ] Loaders properly batched
- [ ] Loaders per-request scoped
- [ ] Caching enabled appropriately

**Vulnerable pattern:**
```typescript
// BAD: N+1 problem
const resolvers = {
  User: {
    orders: async (user) => {
      // Called once per user - N+1!
      return await Order.find({ userId: user.id });
    },
  },
};
```

**Secure pattern:**
```typescript
// GOOD: DataLoader batching
import DataLoader from 'dataloader';

// Create loader factory (per-request)
const createLoaders = () => ({
  ordersByUser: new DataLoader(async (userIds: string[]) => {
    const orders = await Order.find({ userId: { $in: userIds } });
    const ordersByUser = new Map();

    orders.forEach((order) => {
      if (!ordersByUser.has(order.userId)) {
        ordersByUser.set(order.userId, []);
      }
      ordersByUser.get(order.userId).push(order);
    });

    return userIds.map((id) => ordersByUser.get(id) || []);
  }),
});

const resolvers = {
  User: {
    orders: (user, _, { loaders }) => {
      return loaders.ordersByUser.load(user.id);
    },
  },
};
```

### 3.2 Query Analysis

**Search:**
```
Grep: @relation|@hasMany|@belongsTo|joinColumn|ManyToOne|OneToMany
```

**Check for:**
- [ ] Relationship fields use DataLoaders
- [ ] No direct database calls in resolvers
- [ ] Eager loading where appropriate

---

## 4. Mutation Patterns

### 4.1 Mutation Naming

**Search:**
```
Grep: type\s+Mutation|extend\s+type\s+Mutation
```

**Check for:**
- [ ] Verb-first naming (createUser, updateOrder)
- [ ] Consistent prefixes (create, update, delete, add, remove)
- [ ] Clear action description

**Vulnerable pattern:**
```graphql
# BAD: Inconsistent/unclear naming
type Mutation {
  user(input: UserInput!): User        # What action?
  newOrder(data: OrderData!): Order    # Inconsistent prefix
  removeUserFromTeam(userId: ID!, teamId: ID!): Boolean  # Returns Boolean
}
```

**Secure pattern:**
```graphql
# GOOD: Clear, consistent naming
type Mutation {
  createUser(input: CreateUserInput!): CreateUserPayload!
  updateUser(id: ID!, input: UpdateUserInput!): UpdateUserPayload!
  deleteUser(id: ID!): DeleteUserPayload!

  addUserToTeam(userId: ID!, teamId: ID!): AddUserToTeamPayload!
  removeUserFromTeam(userId: ID!, teamId: ID!): RemoveUserFromTeamPayload!
}
```

### 4.2 Mutation Input Types

**Check for:**
- [ ] Single input argument
- [ ] Input type wraps all fields
- [ ] Consistent input naming

**Secure pattern:**
```graphql
# GOOD: Single input argument
mutation CreateUser($input: CreateUserInput!) {
  createUser(input: $input) {
    user {
      id
      email
    }
    errors {
      field
      message
    }
  }
}
```

### 4.3 Mutation Payloads

**Search:**
```
Grep: Payload|Result|Response
```

**Check for:**
- [ ] Payload type wraps result
- [ ] Errors included in payload (not thrown)
- [ ] Affected object returned
- [ ] User errors vs system errors distinguished

**Secure pattern:**
```graphql
type CreateUserPayload {
  "The created user (null if errors)"
  user: User

  "User-facing validation errors"
  errors: [UserError!]!
}

type UserError {
  "Field that caused the error"
  field: String

  "Human-readable error message"
  message: String!

  "Machine-readable error code"
  code: String!
}

type Mutation {
  createUser(input: CreateUserInput!): CreateUserPayload!
}
```

---

## 5. Error Handling

### 5.1 Error Types

**Search:**
```
Grep: GraphQLError|ApolloError|formatError|error.*extensions
```

**Check for:**
- [ ] Custom error types defined
- [ ] Error codes in extensions
- [ ] No sensitive data in errors
- [ ] Stack traces hidden in production

**Vulnerable pattern:**
```typescript
// BAD: Exposing sensitive info
throw new Error(`User ${email} not found in database ${DB_NAME}`);

// BAD: Exposing stack traces
formatError: (error) => error,
```

**Secure pattern:**
```typescript
import { GraphQLError } from 'graphql';

// Custom error class
class NotFoundError extends GraphQLError {
  constructor(resource: string) {
    super(`${resource} not found`, {
      extensions: {
        code: 'NOT_FOUND',
        http: { status: 404 },
      },
    });
  }
}

// Usage
throw new NotFoundError('User');

// Format errors for production
formatError: (error) => {
  if (process.env.NODE_ENV === 'production') {
    // Remove stack trace
    delete error.extensions?.exception;
  }

  // Log for debugging
  console.error(error);

  return {
    message: error.message,
    extensions: {
      code: error.extensions?.code || 'INTERNAL_ERROR',
    },
  };
},
```

### 5.2 Partial Errors

**Check for:**
- [ ] Partial errors supported (nullable fields)
- [ ] Non-null fields don't propagate errors
- [ ] Error boundaries defined

**Secure pattern:**
```graphql
type Query {
  # Nullable - returns null on error without failing whole query
  user(id: ID!): User

  # Non-null list with nullable items - partial results
  users(ids: [ID!]!): [User]!

  # Completely non-null - all or nothing
  me: User!
}
```

---

## 6. Pagination

### 6.1 Cursor-Based Pagination (Relay Connections)

**Search:**
```
Grep: Connection|Edge|PageInfo|cursor|first|after|last|before
```

**Check for:**
- [ ] Relay Connection spec followed
- [ ] PageInfo with hasNextPage, hasPreviousPage
- [ ] Cursor-based, not offset-based
- [ ] first/after and last/before supported

**Secure pattern:**
```graphql
type Query {
  users(
    first: Int
    after: String
    last: Int
    before: String
    filter: UserFilter
  ): UserConnection!
}

type UserConnection {
  edges: [UserEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
}

type UserEdge {
  node: User!
  cursor: String!
}

type PageInfo {
  hasNextPage: Boolean!
  hasPreviousPage: Boolean!
  startCursor: String
  endCursor: String
}
```

**Implementation:**
```typescript
const resolvers = {
  Query: {
    users: async (_, { first = 10, after, filter }) => {
      const limit = Math.min(first, 100);
      const cursor = after ? decodeCursor(after) : null;

      const query = cursor
        ? { ...filter, _id: { $gt: cursor } }
        : filter;

      const nodes = await User.find(query)
        .limit(limit + 1)
        .sort({ _id: 1 });

      const hasNextPage = nodes.length > limit;
      const edges = nodes.slice(0, limit).map((node) => ({
        node,
        cursor: encodeCursor(node._id),
      }));

      return {
        edges,
        pageInfo: {
          hasNextPage,
          hasPreviousPage: !!after,
          startCursor: edges[0]?.cursor,
          endCursor: edges[edges.length - 1]?.cursor,
        },
        totalCount: () => User.countDocuments(filter),
      };
    },
  },
};
```

### 6.2 Offset Pagination (if needed)

**Check for:**
- [ ] Maximum limit enforced
- [ ] Offset limit enforced (deep pagination)
- [ ] Performance warnings for high offsets

**Secure pattern:**
```graphql
type Query {
  # If offset pagination is needed
  users(offset: Int = 0, limit: Int = 20): UserPage!
}

type UserPage {
  items: [User!]!
  total: Int!
  offset: Int!
  limit: Int!
  hasMore: Boolean!
}
```

---

## 7. Naming Conventions

### 7.1 Type Names

**Check for:**
- [ ] PascalCase for types (User, OrderItem)
- [ ] Suffix patterns (UserInput, UserConnection, UserPayload)
- [ ] No abbreviations (use `Organization` not `Org`)

### 7.2 Field Names

**Check for:**
- [ ] camelCase for fields (firstName, createdAt)
- [ ] Boolean fields prefixed (isActive, hasOrders, canEdit)
- [ ] List fields plural (users, orders, items)

### 7.3 Enum Values

**Check for:**
- [ ] SCREAMING_SNAKE_CASE (PENDING, IN_PROGRESS)
- [ ] Descriptive values
- [ ] No numeric prefixes

### 7.4 Argument Names

**Check for:**
- [ ] camelCase (userId, orderFilter)
- [ ] Consistent patterns (input, filter, id)

---

## 8. Deprecation Handling

### 8.1 Deprecation Directive

**Search:**
```
Grep: @deprecated
```

**Check for:**
- [ ] @deprecated directive used
- [ ] Reason provided
- [ ] Migration path documented
- [ ] Sunset date communicated

**Secure pattern:**
```graphql
type User {
  id: ID!
  email: String!

  # Deprecated field with reason
  name: String @deprecated(reason: "Use `firstName` and `lastName` instead")

  firstName: String!
  lastName: String!

  # Deprecated query
  fullName: String @deprecated(reason: "Use `displayName` instead. Will be removed 2025-06-01")
  displayName: String!
}

type Query {
  # Deprecated query
  getUser(id: ID!): User @deprecated(reason: "Use `user(id: ID!)` instead")
  user(id: ID!): User
}
```

### 8.2 Deprecation Tracking

**Check for:**
- [ ] Deprecated fields logged
- [ ] Usage metrics collected
- [ ] Clients notified of deprecations

---

## 9. Subscription Patterns

### 9.1 Subscription Design

**Search:**
```
Grep: type\s+Subscription|subscription|pubsub|subscribe
Glob: **/subscriptions/*.ts, **/resolvers/*.ts
```

**Check for:**
- [ ] Authentication on subscriptions
- [ ] Authorization per event
- [ ] Filtering by user/tenant
- [ ] Proper cleanup on disconnect

**Secure pattern:**
```graphql
type Subscription {
  # Scoped to user's own orders
  orderUpdated(orderId: ID): Order!

  # Filtered by authenticated user
  newMessage(channelId: ID!): Message!
}
```

**Implementation:**
```typescript
const resolvers = {
  Subscription: {
    orderUpdated: {
      subscribe: withFilter(
        () => pubsub.asyncIterator(['ORDER_UPDATED']),
        (payload, variables, context) => {
          // Authorization check
          const userId = context.user?.id;
          if (!userId) return false;

          // Filter to user's own orders
          return payload.order.userId === userId;
        }
      ),
    },

    newMessage: {
      subscribe: async (_, { channelId }, context) => {
        // Check user has access to channel
        const hasAccess = await checkChannelAccess(context.user.id, channelId);
        if (!hasAccess) {
          throw new ForbiddenError('No access to channel');
        }

        return pubsub.asyncIterator([`MESSAGE_${channelId}`]);
      },
    },
  },
};
```

---

## 10. Federation Readiness

### 10.1 Entity Keys

**Search:**
```
Grep: @key|@extends|@external|@provides|@requires
```

**Check for:**
- [ ] @key directive on entities
- [ ] __resolveReference implemented
- [ ] External fields marked
- [ ] Service boundaries clear

**Secure pattern:**
```graphql
# User service
type User @key(fields: "id") {
  id: ID!
  email: String!
  profile: Profile
}

# Order service
extend type User @key(fields: "id") {
  id: ID! @external
  orders: [Order!]!
}

type Order @key(fields: "id") {
  id: ID!
  user: User!
  items: [OrderItem!]!
}
```

### 10.2 Service Boundaries

**Check for:**
- [ ] Clear domain separation
- [ ] Minimal cross-service dependencies
- [ ] Shared types properly extended

---

## 11. Security Patterns

### 11.1 Field-Level Authorization

**Search:**
```
Grep: @auth|@hasRole|@requires|@authorized|authDirective
```

**Check for:**
- [ ] Authentication required for queries
- [ ] Field-level authorization
- [ ] Role-based access control

**Secure pattern:**
```graphql
directive @auth(requires: Role = USER) on FIELD_DEFINITION

enum Role {
  USER
  ADMIN
}

type Query {
  me: User! @auth
  users: [User!]! @auth(requires: ADMIN)
}

type User {
  id: ID!
  email: String! @auth
  role: Role! @auth(requires: ADMIN)
}
```

### 11.2 Query Whitelisting

**Search:**
```
Grep: persistedQueries|whitelisted|allowedQueries|APQ
```

**Check for:**
- [ ] Automatic Persisted Queries (APQ)
- [ ] Query whitelisting in production
- [ ] Unknown queries rejected

---

## 12. Severity Classification

### Critical
- No depth limiting
- No complexity limits
- Subscriptions without authentication
- Sensitive data in error messages
- N+1 queries on large collections

### High
- Missing DataLoader for relationships
- No rate limiting on mutations
- Nullable ID fields
- No input validation
- Missing authentication checks

### Medium
- Poor naming conventions
- Missing deprecation reasons
- Offset pagination instead of cursor
- No error codes in extensions
- Missing type descriptions

### Low
- Missing field descriptions
- Boolean fields without prefix
- Enum values not SCREAMING_CASE
- Missing PageInfo fields
- Non-standard Connection types

### Info
- Federation not implemented
- No persisted queries
- Manual subscription filtering
- Generic error messages

---

## 13. Framework-Specific Patterns

### Apollo Server (Node.js)
```typescript
import { ApolloServer } from '@apollo/server';
import { startStandaloneServer } from '@apollo/server/standalone';
```

### GraphQL Yoga (Node.js)
```typescript
import { createYoga } from 'graphql-yoga';
```

### Strawberry (Python)
```python
import strawberry
from strawberry.fastapi import GraphQLRouter
```

### Hot Chocolate (.NET)
```csharp
services.AddGraphQLServer()
    .AddQueryType<Query>()
    .AddMutationType<Mutation>();
```

### gqlgen (Go)
```go
// gqlgen.yml configuration
```

### Spring GraphQL (Java)
```java
@QueryMapping
@MutationMapping
```

---

## 14. Output Format

For each finding:

```
FINDING: [API02] Title
SEVERITY: Critical|High|Medium|Low|Info
FILE: path/to/file.ts:lineNumber
TYPE: Query|Mutation|Subscription|Type
DESCRIPTION: Detailed explanation of the GraphQL best practice violation
CODE:
```graphql
# Vulnerable schema/query
```
REMEDIATION: Step-by-step fix with secure code example
REFERENCE: https://graphql.org/learn/best-practices/
```
