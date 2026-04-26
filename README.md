# 10 Free AI Coding Prompts That Actually Work

A sample from the [106-prompt pack](https://ifdian.net/a/devpilot). Use these with Claude, ChatGPT, or Copilot.

---

## 1. Generate a Complete API Endpoint

```
Write a [language] REST API endpoint for [resource] with:
- CRUD operations (GET list, GET by id, POST, PUT, DELETE)
- Input validation with specific rules: [rules]
- Proper HTTP status codes for each case
- Pagination for the list endpoint (limit + offset)
- Error response format: { "error": { "code": "...", "message": "..." } }

Framework: [framework]
Database: [database]
```

## 2. Debug Performance Bottleneck

```
I have a [language] application with a performance issue. Here's the profiling output:

[paste profiler output or slow query log]

The expected performance is [target]. Current performance is [actual].

Analyze the profiling data and:
1. Identify the top 3 bottlenecks with line numbers
2. For each bottleneck, explain WHY it's slow
3. Provide the optimized code with comments explaining the change
4. Estimate the performance improvement for each fix
```

## 3. Refactor to Clean Architecture

```
Refactor this [language] code to follow clean architecture principles:

[paste code]

Apply these changes:
1. Separate business logic from framework/IO code
2. Extract interfaces for external dependencies
3. Use dependency injection
4. Split large functions into single-responsibility functions
5. Add proper error types instead of generic errors

Show the refactored code with comments explaining each change.
```

## 4. Write Comprehensive Tests

```
Write tests for this [language] function/module:

[paste code]

Generate:
1. Unit tests for happy path (3 cases)
2. Unit tests for edge cases (5 cases)
3. Unit tests for error conditions (3 cases)
4. Integration test stub showing how to test with real [database/API]
5. Property-based test for input/output invariants

Use [test framework]. Include setup/teardown. Mock external dependencies.
```

## 5. Database Schema Design

```
Design a database schema for [application description]:
- Entities: [list main entities]
- Key relationships: [describe relationships]
- Expected scale: [number of records/requests]
- Access patterns: [most common queries]

Provide:
1. ER diagram in Mermaid syntax
2. CREATE TABLE statements with proper types, constraints, and indexes
3. Migration file (up + down)
4. Common query examples with EXPLAIN analysis
5. Indexing strategy and rationale

Database: [PostgreSQL/MySQL/etc]
```

## 6. Code Review with Security Focus

```
Review this code for security vulnerabilities:

[paste code]

Check for:
1. Injection attacks (SQL, XSS, command injection, LDAP)
2. Authentication/authorization bypass
3. Sensitive data exposure (PII, secrets in logs/responses)
4. Insecure dependencies or deprecated APIs
5. Race conditions or TOCTOU issues
6. CSRF, open redirect, or SSRF vulnerabilities

For each finding: CVSS severity (Critical/High/Medium/Low), affected line, attack scenario, and fix.
```

## 7. API Documentation Generator

```
Generate API documentation for this code:

[paste code or OpenAPI spec]

Create:
1. Endpoint overview table (method, path, auth, description)
2. For each endpoint: request/response examples with real data
3. Error response documentation
4. Rate limiting notes
5. Authentication flow description
6. SDK usage example in [language]

Format: Markdown compatible with [GitBook/Docusaurus/README]
```

## 8. Docker Production Setup

```
Create a production-ready Docker setup for a [language] [framework] application:
- Application: [brief description]
- Database: [type]
- Cache: Redis
- Port: [port]

Generate:
1. Multi-stage Dockerfile (build + runtime, minimal image size)
2. docker-compose.yml with health checks
3. .dockerignore
4. Environment variable template (.env.example)
5. Nginx reverse proxy config with SSL
6. Backup script for the database volume
7. Logging configuration (structured JSON logs)

Security requirements: non-root user, no sensitive data in image, pinned base image version.
```

## 9. React Component with Full Type Safety

```
Create a [React/Vue/Svelte] component for [component description]:

Requirements:
- Props interface with full TypeScript types
- Controlled and uncontrolled modes
- Loading, error, empty, and success states
- Keyboard navigation and ARIA labels
- Responsive design (mobile + desktop)
- [Framework] best practices and patterns

Also provide:
1. Storybook story file
2. Unit test file
3. Usage examples (3 different contexts)
4. CSS Module styles with design tokens
```

## 10. Git Disaster Recovery

```
I have a Git emergency:

[describe the situation: wrong branch, force push, lost commits, etc.]

Current state:
- Branch: [branch name]
- Last known good commit: [hash if known]
- What happened: [describe what went wrong]

Help me:
1. Diagnose what happened (which refs moved, what was lost)
2. Find the lost commits using git reflog and git fsck
3. Provide exact commands to recover (copy-paste ready)
4. Suggest how to prevent this in the future

IMPORTANT: Do not suggest any destructive commands without confirming first.
```

---

## Want all 106 prompts?

Get the complete pack with prompts for code generation, debugging, refactoring, testing, documentation, and architecture → [DevPilot on 爱发电](https://ifdian.net/a/devpilot)

Also available:
- **Dev Environment Kit** — One-command dev machine setup
- **SaaS Landing Templates** — 3 dark-mode, responsive landing pages
