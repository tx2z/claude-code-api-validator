---
description: "[Internal] API validation report template - use /api-validator instead"
disable-model-invocation: true
---

# API Validation Report

**Date:** {{DATE}}
**Scope:** {{SCOPE}}
**Project:** {{PROJECT_NAME}}
**Tech Stack:** {{TECH_STACK}}

---

## API Health Score

<div style="text-align: center; font-size: 48px; font-weight: bold;">
{{HEALTH_SCORE}}/100
</div>

<div style="text-align: center; font-size: 24px; color: {{RATING_COLOR}};">
{{RATING}}
</div>

| Score Range | Rating |
|-------------|--------|
| 90-100 | Excellent |
| 75-89 | Good |
| 60-74 | Fair |
| 40-59 | Poor |
| 0-39 | Critical |

---

## Executive Summary

| Severity | Count | Status |
|----------|-------|--------|
| Critical | {{CRITICAL_COUNT}} | {{CRITICAL_STATUS}} |
| High | {{HIGH_COUNT}} | {{HIGH_STATUS}} |
| Medium | {{MEDIUM_COUNT}} | {{MEDIUM_STATUS}} |
| Low | {{LOW_COUNT}} | {{LOW_STATUS}} |
| Info | {{INFO_COUNT}} | - |

**Total Findings:** {{TOTAL_COUNT}}

### Key Issues

{{KEY_ISSUES_SUMMARY}}

### Categories Validated

| Category | Status | Issues |
|----------|--------|--------|
| REST Best Practices (API01) | {{API01_STATUS}} | {{API01_ISSUES}} |
| GraphQL Best Practices (API02) | {{API02_STATUS}} | {{API02_ISSUES}} |
| OpenAPI Specification (API03) | {{API03_STATUS}} | {{API03_ISSUES}} |
| API Security (API04) | {{API04_STATUS}} | {{API04_ISSUES}} |
| Performance (API05) | {{API05_STATUS}} | {{API05_ISSUES}} |
| Consistency (API06) | {{API06_STATUS}} | {{API06_ISSUES}} |
| Versioning (API07) | {{API07_STATUS}} | {{API07_ISSUES}} |

---

## Endpoints Analyzed

**Total Endpoints:** {{ENDPOINT_COUNT}}

### By HTTP Method

| Method | Count |
|--------|-------|
| GET | {{GET_COUNT}} |
| POST | {{POST_COUNT}} |
| PUT | {{PUT_COUNT}} |
| PATCH | {{PATCH_COUNT}} |
| DELETE | {{DELETE_COUNT}} |

### Endpoint List

{{#ENDPOINTS}}
- `{{METHOD}} {{PATH}}` - {{DESCRIPTION}}
{{/ENDPOINTS}}

---

## Critical Findings

> **Action Required:** These issues pose immediate risk and should be addressed urgently.

{{#CRITICAL_FINDINGS}}

### CRIT-{{INDEX}}: [{{CATEGORY}}] {{TITLE}}

| Attribute | Value |
|-----------|-------|
| **Severity** | Critical |
| **Category** | {{CATEGORY_NAME}} |
| **File** | `{{FILE_PATH}}` |
| **Line** | {{LINE_NUMBER}} |
| **Endpoint** | `{{ENDPOINT}}` |

**Description:**
{{DESCRIPTION}}

**Impact:**
{{IMPACT}}

**Problematic Code:**
```{{LANGUAGE}}
{{CODE_SNIPPET}}
```

**Remediation:**
{{REMEDIATION}}

**Recommended Code:**
```{{LANGUAGE}}
{{RECOMMENDED_CODE}}
```

**References:**
- {{REFERENCE_LINK}}

---

{{/CRITICAL_FINDINGS}}

## High Severity Findings

> **Priority:** Address these findings in the current sprint.

{{#HIGH_FINDINGS}}

### HIGH-{{INDEX}}: [{{CATEGORY}}] {{TITLE}}

| Attribute | Value |
|-----------|-------|
| **Severity** | High |
| **Category** | {{CATEGORY_NAME}} |
| **File** | `{{FILE_PATH}}` |
| **Line** | {{LINE_NUMBER}} |
| **Endpoint** | `{{ENDPOINT}}` |

**Description:**
{{DESCRIPTION}}

**Impact:**
{{IMPACT}}

**Problematic Code:**
```{{LANGUAGE}}
{{CODE_SNIPPET}}
```

**Remediation:**
{{REMEDIATION}}

---

{{/HIGH_FINDINGS}}

## Medium Severity Findings

> **Timeline:** Plan to address within 30 days.

{{#MEDIUM_FINDINGS}}

### MED-{{INDEX}}: [{{CATEGORY}}] {{TITLE}}

- **File:** `{{FILE_PATH}}:{{LINE_NUMBER}}`
- **Endpoint:** `{{ENDPOINT}}`
- **Description:** {{DESCRIPTION}}
- **Remediation:** {{REMEDIATION}}

{{/MEDIUM_FINDINGS}}

---

## Low Severity Findings

> **Timeline:** Address when convenient or during related work.

{{#LOW_FINDINGS}}

- **[{{CATEGORY}}]** {{TITLE}} - `{{FILE_PATH}}:{{LINE_NUMBER}}`
  - {{DESCRIPTION}}
  - Fix: {{REMEDIATION}}

{{/LOW_FINDINGS}}

---

## Informational

> These are best practice suggestions, not violations.

{{#INFO_FINDINGS}}
- **[{{CATEGORY}}]** {{TITLE}} - {{DESCRIPTION}}
{{/INFO_FINDINGS}}

---

## Recommendations Summary

### Immediate Actions (Critical/High)

1. {{IMMEDIATE_1}}
2. {{IMMEDIATE_2}}
3. {{IMMEDIATE_3}}

### Short-Term Improvements (Medium)

1. {{SHORTTERM_1}}
2. {{SHORTTERM_2}}

### Long-Term Enhancements (Low/Best Practices)

1. {{LONGTERM_1}}
2. {{LONGTERM_2}}

---

## Best Practice Highlights

### What You're Doing Well

{{#POSITIVE_FINDINGS}}
- {{POSITIVE_ITEM}}
{{/POSITIVE_FINDINGS}}

### Quick Wins

These improvements require minimal effort but provide significant value:

{{#QUICK_WINS}}
1. {{QUICK_WIN_ITEM}}
{{/QUICK_WINS}}

---

## Appendix

### A. Validation Categories Reference

#### API01 - REST Best Practices

| Check | Description |
|-------|-------------|
| HTTP Methods | Correct usage of GET, POST, PUT, PATCH, DELETE |
| Resource Naming | Plural nouns, kebab-case, clear hierarchy |
| Status Codes | Appropriate response codes |
| Pagination | Cursor/offset implementation |
| HATEOAS | Hypermedia links |

#### API02 - GraphQL Best Practices

| Check | Description |
|-------|-------------|
| Schema Design | Type structure, relationships |
| Query Complexity | Depth/complexity limits |
| N+1 Detection | DataLoader usage |
| Error Handling | Error types, extensions |

#### API03 - OpenAPI/Swagger

| Check | Description |
|-------|-------------|
| Spec Completeness | Required fields, descriptions |
| Schema Definitions | Proper types, refs |
| Security Schemes | Auth documentation |
| Examples | Request/response examples |

#### API04 - Security

| Check | Description |
|-------|-------------|
| Authentication | JWT, OAuth, API keys |
| Authorization | RBAC, BOLA prevention |
| Rate Limiting | Throttling configuration |
| Input Validation | Schema validation |

#### API05 - Performance

| Check | Description |
|-------|-------------|
| Caching | ETags, Cache-Control |
| Compression | gzip, brotli |
| N+1 Queries | Database efficiency |
| Pagination | Database-level limiting |

#### API06 - Consistency

| Check | Description |
|-------|-------------|
| Naming Conventions | camelCase/snake_case |
| Response Structure | Envelope patterns |
| Error Format | Standard error objects |
| Date Formats | ISO 8601 compliance |

#### API07 - Versioning

| Check | Description |
|-------|-------------|
| Version Strategy | URL, header, or query |
| Deprecation | Sunset headers, notices |
| Backward Compatibility | Breaking change detection |
| Migration | Documentation available |

### B. Severity Definitions

| Severity | Description | SLA |
|----------|-------------|-----|
| Critical | Breaks API contract, security flaw, or data loss risk | Immediate |
| High | Significant deviation from standards | This sprint |
| Medium | Best practice violation affecting maintainability | 30 days |
| Low | Minor improvement opportunity | Backlog |
| Info | Informational suggestion | Optional |

### C. Validation Metadata

- **Validator:** Claude Code API Validator
- **Validation Duration:** {{DURATION}}
- **Files Analyzed:** {{FILES_COUNT}}
- **Endpoints Validated:** {{ENDPOINT_COUNT}}

### D. Files Analyzed

**Controllers/Routes ({{CONTROLLER_COUNT}} files):**
{{#CONTROLLER_FILES}}
- `{{FILE_PATH}}`
{{/CONTROLLER_FILES}}

**DTOs/Schemas ({{DTO_COUNT}} files):**
{{#DTO_FILES}}
- `{{FILE_PATH}}`
{{/DTO_FILES}}

**Configuration ({{CONFIG_COUNT}} files):**
{{#CONFIG_FILES}}
- `{{FILE_PATH}}`
{{/CONFIG_FILES}}

**API Specifications ({{SPEC_COUNT}} files):**
{{#SPEC_FILES}}
- `{{FILE_PATH}}`
{{/SPEC_FILES}}

---

## Next Steps

1. **Review Critical Issues** - Address security and contract-breaking issues immediately
2. **Plan High Priority Fixes** - Add to current sprint backlog
3. **Schedule Medium Issues** - Include in next month's planning
4. **Track Progress** - Re-run validation after fixes

---

**Report Generated by Claude Code API Validator**

*For questions or specific category validation, re-run `/api-validator` with appropriate scope.*

*Example: `/api-validator security` for security-only validation.*
