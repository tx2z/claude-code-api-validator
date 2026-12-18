---
name: api-validator
description: Run comprehensive API validation against best practices with specialized agents
argument-hint: "[scope: full|rest|graphql|openapi|security|performance|versioning|consistency]"
allowed-tools: Read Glob Grep Edit Write Agent AskUserQuestion WebSearch Bash(ls *) Bash(cat *) Bash(find *)
disable-model-invocation: true
---

# API Validator

Comprehensive API validation based on industry best practices for REST, GraphQL, OpenAPI, security, performance, consistency, and versioning.

## Validation Scope

Parse `$ARGUMENTS` to determine scope:

| Argument | Description |
|----------|-------------|
| `full` (default) | All validation checks |
| `rest` | REST API best practices only |
| `graphql` | GraphQL best practices only |
| `openapi` | OpenAPI/Swagger spec validation |
| `security` | API security validation only |
| `performance` | Performance analysis only |
| `versioning` | Versioning strategy validation |
| `consistency` | Consistency checking only |

---

## Step 1: Tech Stack Detection

Automatically detect the project's API technology stack:

### 1.1 Check package.json / requirements.txt / go.mod / pom.xml

Look for these patterns:

**Node.js/TypeScript Frameworks:**
- `express` -> Express.js
- `@nestjs/*` -> NestJS
- `fastify` -> Fastify
- `@hapi/*` -> Hapi
- `koa` -> Koa
- `apollo-server*` -> Apollo GraphQL
- `@graphql-yoga/*` -> GraphQL Yoga
- `mercurius` -> Mercurius GraphQL

**Python Frameworks:**
- `fastapi` -> FastAPI
- `django*` -> Django
- `djangorestframework` -> Django REST Framework
- `flask*` -> Flask
- `graphene` -> Graphene GraphQL
- `strawberry-graphql` -> Strawberry GraphQL
- `ariadne` -> Ariadne GraphQL

**PHP Frameworks:**
- `laravel/framework` -> Laravel
- `laravel/lumen` -> Lumen
- `api-platform/*` -> API Platform
- `webonyx/graphql-php` -> GraphQL PHP

**.NET Frameworks:**
- `Microsoft.AspNetCore*` -> ASP.NET Core
- `HotChocolate*` -> Hot Chocolate GraphQL
- `GraphQL.Server*` -> GraphQL.NET

**Go Frameworks:**
- `github.com/gin-gonic/gin` -> Gin
- `github.com/labstack/echo` -> Echo
- `github.com/go-chi/chi` -> Chi
- `github.com/99designs/gqlgen` -> gqlgen

**Java Frameworks:**
- `spring-boot-starter-web` -> Spring Boot
- `spring-boot-starter-graphql` -> Spring GraphQL
- `quarkus*` -> Quarkus
- `io.smallrye/smallrye-graphql` -> SmallRye GraphQL

### 1.2 Check for API specifications

- `openapi.yaml`, `openapi.json`, `swagger.yaml`, `swagger.json` -> OpenAPI specs
- `schema.graphql`, `*.graphql` -> GraphQL schemas
- `*.proto` -> gRPC/Protocol Buffers

### 1.3 Check for API patterns

- `/controllers/`, `/routes/` -> REST endpoints
- `/resolvers/`, `/graphql/` -> GraphQL resolvers
- `/api/v*/` -> Versioned APIs

### 1.4 Present to user

After detection, show:

```
=== Detected API Stack ===

Framework: [NestJS / Express / FastAPI / etc.]
API Type: [REST / GraphQL / Both]
Spec Files: [openapi.yaml / schema.graphql / none]

Authentication:
- [JWT / OAuth / API Key / None detected]

Structure: [Monorepo / Single app]

Is this correct? Provide any corrections or press Enter to continue.
```

Use `AskUserQuestion` to confirm or get corrections.

---

## Step 2: Run Validation Agents

Based on scope, spawn one `Agent` per validation domain. Tell each spawned agent to read its prompt file at the path given below before it starts, and pass it the detected stack.

### Full Validation Agents (run sequentially)

#### Agent 1: REST Best Practices (API01)
- Read: `${CLAUDE_SKILL_DIR}/agents/rest-practices.md`
- Prompt: Include detected framework, validate REST patterns
- Coverage: HTTP methods, resource naming, status codes, pagination, HATEOAS

#### Agent 2: GraphQL Best Practices (API02)
- Condition: Run if GraphQL detected or scope includes graphql
- Read: `${CLAUDE_SKILL_DIR}/agents/graphql-practices.md`
- Prompt: Include GraphQL library, validate schema and patterns
- Coverage: Schema design, N+1 queries, complexity, mutations

#### Agent 3: OpenAPI/Swagger (API03)
- Condition: Run if OpenAPI spec detected or scope includes openapi
- Read: `${CLAUDE_SKILL_DIR}/agents/openapi-spec.md`
- Prompt: Validate specification completeness and quality
- Coverage: Spec completeness, schemas, examples, security definitions

#### Agent 4: API Security (API04)
- Read: `${CLAUDE_SKILL_DIR}/agents/api-security.md`
- Prompt: Include auth patterns detected, validate security
- Coverage: Authentication, authorization, rate limiting, input validation

#### Agent 5: Performance (API05)
- Read: `${CLAUDE_SKILL_DIR}/agents/api-performance.md`
- Prompt: Analyze caching, compression, query efficiency
- Coverage: Caching headers, compression, N+1 queries, payload size

#### Agent 6: Consistency (API06)
- Read: `${CLAUDE_SKILL_DIR}/agents/api-consistency.md`
- Prompt: Check naming patterns and structure consistency
- Coverage: Naming conventions, response structure, error formats

#### Agent 7: Versioning (API07)
- Read: `${CLAUDE_SKILL_DIR}/agents/api-versioning.md`
- Prompt: Validate versioning strategy and compatibility
- Coverage: Version strategy, deprecation, backward compatibility

### Scope-Specific Agents

| Scope | Agents to Run |
|-------|---------------|
| `rest` | API01 only |
| `graphql` | API02 only |
| `openapi` | API03 only |
| `security` | API04 only |
| `performance` | API05 only |
| `consistency` | API06 only |
| `versioning` | API07 only |

---

## Step 3: Collect Findings

Each agent returns findings in this format:

```
FINDING: [CATEGORY-ID] Title
SEVERITY: Critical|High|Medium|Low|Info
FILE: path/to/file.ts:lineNumber
ENDPOINT: GET /api/users/:id (if applicable)
DESCRIPTION: What the issue is
CODE:
```[language]
// Code snippet
```
REMEDIATION: How to fix
REFERENCE: Link to best practice documentation
```

Aggregate all findings and:
1. Deduplicate similar findings
2. Sort by severity (Critical -> Info)
3. Group by category
4. Calculate API Health Score

### API Health Score Calculation

```
Score = 100 - (Critical * 15) - (High * 8) - (Medium * 3) - (Low * 1)
Minimum score: 0
```

| Score Range | Rating |
|-------------|--------|
| 90-100 | Excellent |
| 75-89 | Good |
| 60-74 | Fair |
| 40-59 | Poor |
| 0-39 | Critical |

---

## Step 4: Generate Report

Create report at: `api-reports/YYYY-MM-DD-HHmm-validation.md`

Use the template from `${CLAUDE_SKILL_DIR}/templates/api-validation-report.md`

Report structure:
1. **API Health Score** - Overall score and rating
2. **Executive Summary** - Severity counts, key issues
3. **Endpoints Analyzed** - List of endpoints checked
4. **Critical Findings** - Full details with remediation
5. **High Findings** - Full details with remediation
6. **Medium Findings** - Abbreviated format
7. **Low Findings** - List format
8. **Informational** - Suggestions and best practices
9. **Recommendations** - Prioritized action items
10. **Appendix** - Validation metadata

---

## Step 5: Fix Mode

After generating the report:

```
=== API Validation Complete ===

Report saved to: api-reports/YYYY-MM-DD-HHmm-validation.md

API Health Score: XX/100 (Rating)

Summary:
- Critical: X
- High: X
- Medium: X
- Low: X

Would you like to review and fix Critical/High issues?
```

If user confirms, for each Critical/High finding:

1. Show the finding details
2. Display code with context (5 lines before/after)
3. Propose a fix with explanation
4. Ask for confirmation before applying
5. Apply fix using Edit tool
6. Run type-check/linting after fixes
7. Move to next finding

---

## Validation Categories Reference

### Best Practice Categories

| ID | Category | Agent |
|----|----------|-------|
| API01 | REST Best Practices | rest-practices |
| API02 | GraphQL Best Practices | graphql-practices |
| API03 | OpenAPI/Swagger | openapi-spec |
| API04 | API Security | api-security |
| API05 | Performance | api-performance |
| API06 | Consistency | api-consistency |
| API07 | Versioning | api-versioning |

### Severity Definitions

| Severity | Description | SLA |
|----------|-------------|-----|
| Critical | Breaks API contract, security flaw, or data loss risk | Immediate |
| High | Significant deviation from standards | This sprint |
| Medium | Best practice violation affecting maintainability | 30 days |
| Low | Minor improvement opportunity | Backlog |
| Info | Informational suggestion | Optional |

---

## Customization Points

To adapt it, install it with the manual copy (a plugin install is overwritten on update) and modify:

1. **Tech stack detection** (Step 1) - Add patterns for your frameworks
2. **Agent prompts** (Step 2) - Customize for your tech stack
3. **Report path** - Change `api-reports/` if needed
4. **Severity thresholds** - Adjust what counts as Critical/High/etc.
5. **Health score weights** - Modify scoring formula
