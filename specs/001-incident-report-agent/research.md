# Research: Incident Report Agent

**Branch**: `001-incident-report-agent` | **Date**: 2026-04-08

## Decision 1: MCP Server Framework — FastMCP (high-level) vs low-level `Server`

**Decision**: Use **FastMCP** (the high-level `mcp[cli]` API).

**Rationale**: FastMCP provides decorator-based tool registration (`@mcp.tool()`), automatic JSON Schema generation from Python type hints, built-in progress reporting via `Context`, and built-in logging — all with minimal boilerplate. A tool definition is as simple as a decorated async function with type-annotated parameters. The low-level `Server` class requires manually constructing `CallToolResult` objects, registering handlers, and managing protocol details that add complexity with no benefit for our use case.

**Alternatives Considered**:
- **Low-level `mcp.server.Server`**: Full control over protocol messages; rejected because we don't need custom protocol handling and it adds significant boilerplate.
- **Custom stdio JSON-RPC server**: Maximum flexibility; rejected because re-implementing the MCP protocol is unnecessary when an official SDK exists.

---

## Decision 2: HTTP Client — `httpx` vs `requests` vs `aiohttp`

**Decision**: Use **`httpx`** with async support (`httpx.AsyncClient`).

**Rationale**: FastMCP tool handlers are async functions. `httpx` provides native async/await support with an API nearly identical to `requests` (easy to learn), built-in timeout configuration (connect, read, write, pool), automatic connection pooling, and first-class support for both REST (PagerDuty) and GraphQL POST (New Relic NerdGraph) calls. The `respx` library provides excellent mock support for testing.

**Alternatives Considered**:
- **`requests`**: Synchronous only; would block the async event loop. Could use `run_in_executor` but adds unnecessary complexity. Rejected.
- **`aiohttp`**: Fully async but has a different API style (session-based context managers), less intuitive timeout configuration, and the `aresponses` mocking library is less mature than `respx`. Rejected.

---

## Decision 3: PagerDuty API — REST v2 Endpoints & Auth Pattern

**Decision**: Use **PagerDuty REST API v2** with token-based authentication.

**Rationale**: PagerDuty REST API v2 is the current stable API. Two endpoints cover our needs:
- `GET /incidents/{id}` — returns full incident details (title, description, severity, status, urgency, timestamps, service references, assignments, escalation policy).
- `GET /incidents/{id}/log_entries` — returns the chronological timeline of incident events (triggered, acknowledged, escalated, resolved, annotated).

Authentication uses the `Authorization: Token token={PAGERDUTY_API_TOKEN}` header. The API returns JSON with a consistent envelope pattern (`{ "incident": { ... } }` and `{ "log_entries": [...] }`).

**Key implementation details**:
- Incident ID format: alphanumeric string (e.g., `PABC123`). Validate with regex `^[A-Z0-9]+$` (case-insensitive).
- Log entries are paginated; use `?offset=` and `?limit=` parameters. Default limit is 25; max is 100. Fetch all pages.
- Rate limit: 900 requests/minute per account. Handle 429 responses with `Retry-After` header.
- Include query parameter `include[]=services,assignees,escalation_policies` to embed related resources in a single call.

**Alternatives Considered**:
- **PagerDuty Events API v2**: For sending events to PagerDuty, not for reading incident data. Not applicable.
- **PagerDuty GraphQL API**: Not publicly available. REST v2 is the only option.

---

## Decision 4: New Relic API — NerdGraph + NRQL Query Strategy

**Decision**: Use **New Relic NerdGraph API** (GraphQL) with embedded **NRQL queries** for all data retrieval.

**Rationale**: NerdGraph is New Relic's primary API, providing a single GraphQL endpoint (`https://api.newrelic.com/graphql`) that supports NRQL queries for logs, metrics, error traces, and events. Authentication uses the `API-Key: {NEWRELIC_API_KEY}` header. A single GraphQL mutation wrapping `nrql(query: "...")` allows us to query any data type with consistent patterns.

**NRQL query templates**:

1. **Logs** (from `Log` event type):
   ```nrql
   SELECT timestamp, message, level, service_name
   FROM Log
   WHERE service_name IN ('svc1', 'svc2')
   SINCE '2026-04-07 10:00:00'
   UNTIL '2026-04-07 12:00:00'
   LIMIT 50
   ```

2. **Error traces** (from `TransactionError` event type):
   ```nrql
   SELECT timestamp, error.message, error.class, transactionName, appName
   FROM TransactionError
   WHERE appName IN ('svc1', 'svc2')
   SINCE '2026-04-07 10:00:00'
   UNTIL '2026-04-07 12:00:00'
   LIMIT 50
   ```

3. **Metrics** (from `Metric` event type — response time, error rate):
   ```nrql
   SELECT average(duration), count(*), percentage(count(*), WHERE error IS true) AS 'error_rate'
   FROM Transaction
   WHERE appName IN ('svc1', 'svc2')
   SINCE '2026-04-07 10:00:00'
   UNTIL '2026-04-07 12:00:00'
   FACET appName
   TIMESERIES 5 MINUTES
   ```

**GraphQL wrapper**:
```graphql
{
  actor {
    account(id: ACCOUNT_ID) {
      nrql(query: "NRQL_QUERY_HERE") {
        results
      }
    }
  }
}
```

**Key implementation details**:
- Account ID (`NEWRELIC_ACCOUNT_ID`) is required for all queries.
- Time windows: Use ISO 8601 timestamps. Extend 15 minutes before incident trigger time.
- Per-type result caps (configurable via `config.py`): 50 log entries, 50 error traces, 10 metric series.
- Rate limit: 25 concurrent requests per account. Serialize queries sequentially within a single incident request.
- Handle `errors` array in GraphQL response for partial failures.

**Alternatives Considered**:
- **New Relic REST API v2**: Deprecated in favor of NerdGraph. Limited functionality. Rejected.
- **New Relic Insights Query API**: Legacy; NerdGraph subsumes its capabilities. Rejected.
- **Direct NRQL API endpoint**: Does not exist as a standalone endpoint; NRQL is always embedded in NerdGraph. Not an option.

---

## Decision 5: Data Models — Pydantic v2

**Decision**: Use **Pydantic v2** for all data models (request parsing, response validation, internal entities).

**Rationale**: Pydantic v2 provides type-safe data validation, automatic JSON serialization/deserialization, clear field definitions with defaults and constraints, and excellent integration with FastMCP (which uses Pydantic for tool parameter/return type schemas). Using Pydantic for both API response parsing and internal domain models ensures a single consistent validation layer.

**Key patterns**:
- Use `model_validator` for cross-field validation (e.g., resolution_time must be after creation_time).
- Use `field_validator` for format validation (e.g., incident ID regex).
- Use `ConfigDict(frozen=True)` for immutable models where appropriate.
- Use `alias` fields for mapping PagerDuty/New Relic JSON keys to Pythonic names.

**Alternatives Considered**:
- **dataclasses**: No built-in validation or JSON schema generation. Would require manual validation code. Rejected.
- **attrs**: Good validation support but lacks automatic JSON schema generation and FastMCP integration. Rejected.
- **TypedDict**: No runtime validation at all. Rejected.

---

## Decision 6: Service Name Mapping — PagerDuty ↔ New Relic

**Decision**: Use a **JSON configuration file** (`service_mapping.json`) with optional environment variable override, loaded at startup.

**Rationale**: PagerDuty service names often differ from New Relic entity names (e.g., PagerDuty: "EC2 Monitoring Service", New Relic: "ec2-monitoring-service"). A simple JSON mapping file provides:
- Explicit bidirectional mapping without complex heuristics.
- Easy configuration by the user (edit a JSON file).
- Environment variable override (`SERVICE_MAPPING_JSON`) for deployment flexibility.
- Default pass-through behavior (unmapped names used as-is) for organizations with consistent naming.

**Mapping file format**:
```json
{
  "EC2 Monitoring Service": "ec2-monitoring-service",
  "API Gateway": "api-gateway-prod"
}
```

**Lookup logic**: Given a PagerDuty service name, check the mapping dict. If found, use the mapped name for New Relic queries. If not found, use the original name as-is (pass-through).

**Alternatives Considered**:
- **Hardcoded mapping**: Not maintainable. Rejected.
- **Fuzzy matching / Levenshtein distance**: Too unreliable; could produce false matches. Rejected.
- **Environment variable per mapping**: Doesn't scale with many services. Rejected.
- **Database table**: Over-engineered for a stateless agent. Rejected.

---

## Decision 7: Error Handling Strategy

**Decision**: Use a **custom exception hierarchy** with user-facing message generation.

**Rationale**: The constitution requires actionable error messages (what happened, why, what to do) and prohibits raw stack traces in user output. A custom exception hierarchy allows:
- Each exception type to carry both a technical message (for logs) and a user-facing message (for report output).
- Centralized error formatting in the MCP tool handlers.
- Clear categorization: `ConfigurationError` (missing env vars), `PagerDutyAPIError` (API failures), `NewRelicAPIError` (NerdGraph failures), `IncidentNotFoundError` (404), `RateLimitError` (429).

**Exception hierarchy**:
```
DutyAgentError (base)
├── ConfigurationError      # Missing env vars, invalid config
├── PagerDutyAPIError       # PD REST API failures
│   ├── IncidentNotFoundError   # 404 - incident ID not found
│   └── RateLimitError          # 429 - rate limited
├── NewRelicAPIError        # NR NerdGraph failures
│   └── NRQLQueryError          # Invalid NRQL or partial failure
└── ReportGenerationError   # Report assembly failures
```

**Alternatives Considered**:
- **Return error strings**: No type safety, hard to handle programmatically. Rejected.
- **Result monad pattern (Ok/Err)**: Overly functional for Python; adds learning curve without clear benefit. Rejected.
- **Standard library exceptions only**: Insufficient for user-facing message requirements. Rejected.

---

## Decision 8: Retry & Resilience — httpx + tenacity

**Decision**: Use **`tenacity`** library for retry logic with exponential backoff.

**Rationale**: The constitution requires retry with exponential backoff (max 3 retries) and explicit timeouts. `tenacity` is the standard Python retry library — it provides decorators with configurable retry conditions, wait strategies, and stop conditions. Combined with `httpx` timeout configuration, this gives:
- Connect timeout: 10s
- Read timeout: 30s
- Retry on: 429 (rate limit), 502/503/504 (transient server errors), `httpx.ConnectError`, `httpx.ReadTimeout`
- Wait: Exponential backoff starting at 1s (1s → 2s → 4s)
- Stop: After 3 attempts

**Alternatives Considered**:
- **Manual retry loop**: Error-prone, doesn't handle edge cases (jitter, specific exception types). Rejected.
- **`urllib3.util.retry.Retry`**: Only works with `urllib3`/`requests`, not `httpx`. Rejected.
- **`backoff` library**: Similar to `tenacity` but less actively maintained and fewer features. Rejected.

---

## Decision 9: Report Output Format — Markdown

**Decision**: Generate reports as **structured Markdown text**.

**Rationale**: The spec requires output suitable for chat interfaces (Slack, Teams, LLM chat) and easy copy-paste into collaboration tools. Markdown is:
- Universally rendered in chat platforms, GitHub, Confluence, and documentation tools.
- Structured enough for clear sections (headers, tables, code blocks) without requiring a rendering engine.
- Compatible with MCP tool string returns (the LLM client renders Markdown natively).

**Report structure**:
```markdown
# Incident Report: {incident_title}

## Incident Overview
| Field | Value |
|-------|-------|
| ID | ... |
| Status | ... |
...

## Timeline
| Time | Event | Actor |
|------|-------|-------|
...

## Observability Data
### Logs
...
### Error Traces
...
### Metrics
...

## Analysis
...

## Recommendations
1. **{action}** — {rationale} (Priority: {level})
...
```

**Alternatives Considered**:
- **JSON output**: Machine-readable but poor human readability in chat. Rejected for primary output (available via `--format json` if added later).
- **HTML**: Requires rendering engine; not all chat clients support HTML. Rejected.
- **Plain text**: No structure or formatting. Rejected.
