# Implementation Plan: Incident Report Agent

**Branch**: `001-incident-report-agent` | **Date**: 2026-04-08 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-incident-report-agent/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/plan-template.md` for the execution workflow.

## Summary

Build a Python-based MCP (Model Context Protocol) server that exposes tools for incident investigation. Given a PagerDuty incident ID, the agent retrieves incident details and timeline from the PagerDuty REST API, correlates related logs/metrics/error traces from the New Relic NerdGraph API (using NRQL queries), assembles a consolidated Markdown incident report, and generates an analysis with actionable recommendations. The MCP server architecture enables the agent to be consumed by any MCP-compatible LLM client (e.g., Claude Desktop, VS Code Copilot) as a set of discrete tools.

## Technical Context

**Language/Version**: Python 3.11+  
**Primary Dependencies**: `mcp[cli]` (MCP Python SDK / FastMCP), `httpx` (async HTTP client for PagerDuty REST & New Relic NerdGraph), `pydantic` (data models & validation)  
**Storage**: N/A (stateless — no persistent storage; all data fetched on demand from external APIs)  
**Testing**: `pytest` with `pytest-asyncio`, `pytest-cov`; `respx` for mocking httpx calls  
**Target Platform**: Cross-platform (Windows, macOS, Linux) — runs as a stdio-based MCP server process  
**Project Type**: MCP server (conversational agent tooling exposed via Model Context Protocol)  
**Performance Goals**: Single-incident lookup < 5s (PagerDuty only); full report with New Relic correlation < 60s for a typical incident (single service, < 4h duration)  
**Constraints**: Connect timeout ≤ 10s, read timeout ≤ 30s per external call; max 3 retries with exponential backoff; per-type result caps on New Relic data (configurable, default 50 log entries, 50 error traces, 10 metric series)  
**Scale/Scope**: Single-user, on-demand invocation; one incident at a time; up to 5 impacted services per incident

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|-----------|------|--------|
| I. Code Quality | Single-responsibility functions; no hardcoded values (API keys via env vars); docstrings on all public modules/classes/functions; explicit error handling; DRY utilities | ✅ PASS — Design uses env vars for credentials, modular service layer, Pydantic models with docstrings |
| II. Testing Standards | TDD cycle; ≥80% line coverage; 100% on critical paths; unit tests with mocked external calls; integration tests tagged separately | ✅ PASS — pytest + respx for mocking; integration tests marked `@pytest.mark.integration`; coverage enforced in CI |
| III. UX Consistency | Consistent report format; actionable error messages (what/why/action); no raw stack traces to user; progress feedback for operations >1s | ✅ PASS — Structured Markdown report template; error classes with user-facing messages; MCP progress reporting via `ctx.report_progress()` |
| IV. Performance | Single-item lookup <5s; batch <30s; explicit timeouts (connect ≤10s, read ≤30s); retry with exponential backoff (max 3); circuit breaker for extended outages; graceful degradation | ✅ PASS — httpx with configurable timeouts; retry decorator; New Relic graceful degradation (PD-only report if NR unavailable) |
| Dev Workflow | Branch from main; pre-commit (ruff, mypy, pytest); PR requires CI pass + no coverage decrease | ✅ PASS — pyproject.toml configures ruff, mypy, pytest; pre-commit hooks defined |

## Project Structure

### Documentation (this feature)

```text
specs/001-incident-report-agent/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output (MCP tool schemas)
│   └── tools.md
└── tasks.md             # Phase 2 output (/speckit.tasks command)
```

### Source Code (repository root)

```text
duty_agent/
├── __init__.py
├── server.py                  # FastMCP server entry point & tool registrations
├── config.py                  # Configuration (env vars, defaults, result caps)
├── models/
│   ├── __init__.py
│   ├── pagerduty.py           # Pydantic models for PagerDuty data
│   ├── newrelic.py            # Pydantic models for New Relic data
│   └── report.py              # Pydantic models for the consolidated report
├── services/
│   ├── __init__.py
│   ├── pagerduty_client.py    # PagerDuty REST API client
│   ├── newrelic_client.py     # New Relic NerdGraph API client
│   ├── report_builder.py      # Assembles consolidated Markdown report
│   └── analyzer.py            # Incident analysis & recommendation engine
├── utils/
│   ├── __init__.py
│   ├── http.py                # Shared HTTP client with retry/timeout logic
│   ├── formatting.py          # Timestamp formatting, Markdown helpers
│   └── errors.py              # Custom exception hierarchy with user-facing messages
└── service_mapping.py         # PagerDuty ↔ New Relic service name mapping config

tests/
├── __init__.py
├── conftest.py                # Shared fixtures (mock API responses, sample data)
├── unit/
│   ├── __init__.py
│   ├── test_config.py
│   ├── test_pagerduty_models.py
│   ├── test_newrelic_models.py
│   ├── test_report_models.py
│   ├── test_pagerduty_client.py
│   ├── test_newrelic_client.py
│   ├── test_report_builder.py
│   ├── test_analyzer.py
│   ├── test_http_utils.py
│   ├── test_formatting.py
│   └── test_errors.py
├── integration/
│   ├── __init__.py
│   ├── test_pagerduty_integration.py
│   └── test_newrelic_integration.py
└── contract/
    ├── __init__.py
    └── test_mcp_tools.py      # MCP tool contract tests (input/output schemas)
```

**Structure Decision**: Single-project layout. The MCP server is a single Python package (`duty_agent/`) with a clear separation of models, services, and utilities. Tests mirror the source structure with unit, integration, and contract test directories. This is the simplest structure that satisfies the constitution's single-responsibility and testability requirements.

## Complexity Tracking

> No constitution violations detected. All design decisions align with the constitution principles.
