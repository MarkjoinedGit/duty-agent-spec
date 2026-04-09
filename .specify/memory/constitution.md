# Retrieve Incident Info Agent Constitution

## Core Principles

### I. Code Quality

All code must be clean, readable, and maintainable. Follow the language's idiomatic style conventions and enforce them with automated linters and formatters. Functions and methods must have a single responsibility — if a function does more than one thing, split it. No hardcoded values — use configuration, constants, or environment variables. Every module, class, and public function must include documentation (docstrings, JSDoc, etc.) explaining its purpose, parameters, and return values. DRY principle enforced — extract shared logic into reusable utilities rather than duplicating. Dead code, commented-out blocks, and unused imports must be removed before merge. Error handling must be explicit — never silently swallow exceptions. All code paths must handle failure gracefully with meaningful error context. Naming must be descriptive and consistent: variables describe what they hold, functions describe what they do.

### II. Testing Standards (NON-NEGOTIABLE)

**Test-Driven Development**: Write tests first → confirm they fail → implement → confirm they pass → refactor. This cycle is mandatory for all new features and bug fixes.

**Coverage**: Minimum **80% line coverage** for all modules. Critical paths (error handling, edge cases, boundary conditions) must have **100% coverage**.

**Unit tests**: Every public function and method must have unit tests. Tests must be fast (< 1s each), isolated (no shared state between tests), and deterministic (no flaky tests). External dependencies (APIs, databases, file systems) must be mocked or stubbed.

**Integration tests**: Required for any component that communicates with external services or systems. Must be tagged/marked separately so they can be excluded from fast CI runs. Must use dedicated test fixtures or environments — never run against production.

**Test quality**: Tests must verify behavior, not implementation. Each test must have a clear name describing the scenario and expected outcome. Arrange-Act-Assert pattern enforced. No logic (conditionals, loops) inside tests.

### III. User Experience Consistency

All user-facing output must follow a consistent, predictable format across the entire application. Error messages must be **actionable** — always include: what happened, why it happened, and what the user can do about it. Never expose raw stack traces, internal IDs, or technical jargon to end users. Loading states and progress feedback are mandatory for any operation that takes longer than **1 second**. CLI tools must provide meaningful `--help` output with usage examples. All commands and options must use consistent naming conventions (e.g., always `--output-format`, never sometimes `--format` and sometimes `--output`). Exit codes must be well-defined and documented: `0` = success, non-zero = specific failure categories. Support both human-readable and machine-parseable output (e.g., `--format json|text`). User-facing text must be clear, concise, and free of typos. Backward compatibility in output format must be maintained — breaking changes require a major version bump and migration guide.

### IV. Performance Requirements

**Response time targets**: Operations must complete within defined time budgets. Single-item lookups: < **5 seconds**. Batch operations: < **30 seconds**. Background/async tasks must return an acknowledgment within **2 seconds**.

**Resource efficiency**: No unbounded loops, queries, or data structures. All collection operations must have explicit limits. Use pagination or streaming for large data sets — never load everything into memory at once. Database and API queries must be optimized: no N+1 queries, use indexes, select only needed fields.

**Resilience**: All external calls (HTTP, database, third-party APIs) must have explicit **timeouts** — connect timeout ≤ 10s, read timeout ≤ 30s. Implement retry logic with exponential backoff for transient failures (max 3 retries). Circuit breaker pattern for dependencies that may be unavailable for extended periods. Graceful degradation required — if a non-critical dependency is down, the core functionality must still work with reduced capability rather than total failure.

**Monitoring**: Track and log response times for key operations. Performance regressions must be caught in CI — add benchmarks for critical paths.

## Development Workflow & Quality Gates

1. **Branch from `main`** — feature branches named `feature/<description>` or `fix/<description>`
2. **Pre-commit checks** — linter, formatter, type checker, and unit tests must all pass locally before pushing
3. **Pull request requirements** — tests pass in CI, no decrease in coverage, no unresolved review comments
4. **Review criteria** — reviewer verifies: documentation present, error handling complete, tests cover new logic, no hardcoded values, consistent UX patterns followed
5. **Merge to main** — squash merge preferred; commit message summarizes the change and references related issues

## Governance

This constitution is the authoritative guide for all development on this project. All pull requests and code reviews must verify compliance with these principles. Deviations require explicit justification documented in the PR description and team approval. Amendments to this constitution must include: the proposed change, rationale, and a migration plan for existing code that becomes non-compliant.

**Version**: 1.0.0 | **Ratified**: 2026-04-07 | **Last Amended**: 2026-04-07
