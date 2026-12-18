# Claude Code API Validator

A comprehensive API validation plugin for [Claude Code](https://claude.ai/claude-code) that validates APIs against industry best practices using specialized AI agents.

## Features

- **REST Best Practices** - HTTP methods, resource naming, URL structure, status codes
- **GraphQL Best Practices** - Schema design, query complexity, N+1 detection
- **OpenAPI/Swagger Validation** - Spec completeness, documentation quality
- **API Security** - Authentication, authorization, input validation, rate limiting
- **Performance Analysis** - Caching, compression, query efficiency
- **Consistency Checking** - Naming patterns, response structure, error formats
- **Versioning Analysis** - Strategy validation, backward compatibility

## Requirements

- [Claude Code CLI](https://claude.ai/claude-code) installed and configured
- An API project to validate

## Installation

### A. As a plugin

```
/plugin marketplace add tx2z/claude-code-api-validator
/plugin install api-validator@claude-code-api-validator
```

The skill is invoked as `/api-validator:api-validator`. It is also in the tx2z/claude-code-commands marketplace as `api-validator@claude-code-commands`.

### B. Manual copy

```bash
git clone https://github.com/tx2z/claude-code-api-validator
mkdir -p /path/to/project/.claude/skills
cp -R claude-code-api-validator/skills/api-validator /path/to/project/.claude/skills/
```

The skill is then invoked as `/api-validator`.

Optionally add `api-reports/` to your `.gitignore`:

```bash
echo "api-reports/" >> .gitignore
```

## Usage

Installed as a plugin, the command is `/api-validator:api-validator`; with the manual copy it is `/api-validator`. The examples below use the short form.

In Claude Code, run the skill (`/api-validator:api-validator` as a plugin, `/api-validator` after a manual copy):

```
/api-validator
```

### Validation Modes

| Command | Description |
|---------|-------------|
| `/api-validator` | Full validation (all checks) |
| `/api-validator rest` | REST API best practices only |
| `/api-validator graphql` | GraphQL best practices only |
| `/api-validator openapi` | OpenAPI/Swagger spec validation |
| `/api-validator security` | API security validation only |
| `/api-validator performance` | Performance analysis only |
| `/api-validator versioning` | Versioning strategy validation |
| `/api-validator consistency` | Consistency checking only |

## Validation Categories

### API01 - REST Best Practices

| Check | Description |
|-------|-------------|
| HTTP Methods | Correct usage of GET, POST, PUT, PATCH, DELETE |
| Resource Naming | Plural nouns, kebab-case, clear hierarchy |
| URL Structure | Proper nesting, query parameters |
| Status Codes | Appropriate response codes |
| Response Format | Consistent JSON structure |
| Pagination | Cursor/offset implementation |
| HATEOAS | Hypermedia links |
| Idempotency | Safe operation guarantees |

### API02 - GraphQL Best Practices

| Check | Description |
|-------|-------------|
| Schema Design | Type structure, relationships |
| Query Complexity | Depth/complexity limits |
| N+1 Detection | DataLoader usage |
| Mutations | Input types, return values |
| Error Handling | Error types, extensions |
| Pagination | Relay-style connections |
| Subscriptions | Real-time patterns |

### API03 - OpenAPI/Swagger

| Check | Description |
|-------|-------------|
| Spec Completeness | Required fields, descriptions |
| Schema Definitions | Proper types, refs |
| Examples | Request/response examples |
| Security Schemes | Auth documentation |
| Error Responses | Error documentation |
| Versioning | API version info |

### API04 - Security

| Check | Description |
|-------|-------------|
| Authentication | JWT, OAuth, API keys |
| Authorization | RBAC, scopes |
| Rate Limiting | Throttling configuration |
| Input Validation | Schema validation, sanitization |
| CORS | Cross-origin configuration |
| Error Exposure | Sensitive info leakage |

### API05 - Performance

| Check | Description |
|-------|-------------|
| Caching | ETags, Cache-Control |
| Compression | gzip, brotli |
| Payload Size | Response optimization |
| N+1 Queries | Database efficiency |
| Async Operations | Background processing |
| Connection Pooling | Resource management |

### API06 - Consistency

| Check | Description |
|-------|-------------|
| Naming Conventions | camelCase/snake_case |
| Response Structure | Envelope patterns |
| Error Format | Standard error objects |
| Date Formats | ISO 8601 compliance |
| Null Handling | Consistent null/undefined |

### API07 - Versioning

| Check | Description |
|-------|-------------|
| Version Strategy | URL, header, or query |
| Backward Compatibility | Breaking change detection |
| Deprecation | Sunset headers, notices |
| Migration Guides | Version transition docs |

## Supported Tech Stacks

The validator auto-detects and adapts to:

**Node.js/TypeScript:**
- Express.js
- NestJS
- Fastify
- Hapi

**Python:**
- FastAPI
- Django REST Framework
- Flask

**PHP:**
- Laravel
- Lumen

**.NET:**
- ASP.NET Core
- ASP.NET Web API

**Go:**
- Gin
- Echo
- Chi

**Java:**
- Spring Boot
- JAX-RS
- Quarkus

## How It Works

1. **Tech Stack Detection** - Automatically detects your API framework and patterns
2. **Agent Execution** - Spawns specialized agents for each validation domain
3. **Pattern Analysis** - Analyzes code against best practice patterns
4. **Finding Collection** - Aggregates and deduplicates findings
5. **Report Generation** - Creates a markdown report in `api-reports/`
6. **Fix Mode** - Optionally offers to fix Critical/High issues

## Output

Reports are saved to `api-reports/YYYY-MM-DD-HHmm-validation.md` with:

- API Health Score (0-100)
- Executive Summary (severity counts)
- Endpoints Analyzed
- Critical Findings (full details + remediation)
- High Findings (full details + remediation)
- Medium Findings (abbreviated)
- Low Findings (list format)
- Best Practice Recommendations

## Severity Levels

| Level | Description | Action |
|-------|-------------|--------|
| Critical | Breaks API contract or security | Fix immediately |
| High | Significant deviation from standards | Fix this sprint |
| Medium | Best practice violation | Plan to fix |
| Low | Minor improvement opportunity | Fix when convenient |
| Info | Informational/suggestion | Consider |

## Customization

To customise, use the manual copy and edit `.claude/skills/api-validator/...` in your project (a plugin install is overwritten on update).

1. **Tech stack detection** - Modify Step 1 in `skills/api-validator/SKILL.md`
2. **Agent behavior** - Edit individual agents in `skills/api-validator/agents/`
3. **Report format** - Modify `skills/api-validator/templates/api-validation-report.md`
4. **Severity thresholds** - Adjust in agent files

## Contributing

Contributions welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Submit a pull request

## License

MIT License - see [LICENSE](LICENSE) file.

## Disclaimer

This tool performs static analysis and pattern matching. It provides guidance based on industry best practices but cannot guarantee detection of all issues. Always perform manual API reviews and testing for production systems.

## References

- [REST API Design Best Practices](https://restfulapi.net/)
- [GraphQL Best Practices](https://graphql.org/learn/best-practices/)
- [OpenAPI Specification](https://swagger.io/specification/)
- [OWASP API Security](https://owasp.org/API-Security/)
- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code)
