# Tasks: Incident Report Agent

**Input**: Design documents from `/specs/001-incident-report-agent/`
**Prerequisites**: plan.md ✅, spec.md ✅, research.md ✅, data-model.md ✅, contracts/tools.md ✅, quickstart.md ✅

**Tests**: Included — the constitution mandates TDD (write tests first → confirm fail → implement → confirm pass → refactor).

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3, US4)
- Include exact file paths in descriptions

## Path Conventions

- **Package**: `duty_agent/` at repository root
- **Tests**: `tests/` at repository root (mirrors `duty_agent/` structure)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization, dependency installation, and directory scaffolding

- [x] T001 Initialize Python project with `uv init --name duty-agent --python ">=3.11"` and add production dependencies (`mcp[cli]`, `httpx`, `pydantic`, `tenacity`) and dev dependencies (`pytest`, `pytest-asyncio`, `pytest-cov`, `respx`, `ruff`, `mypy`) per quickstart.md
- [x] T002 Create project directory structure with all `__init__.py` files: `duty_agent/__init__.py`, `duty_agent/models/__init__.py`, `duty_agent/services/__init__.py`, `duty_agent/utils/__init__.py`, `tests/__init__.py`, `tests/unit/__init__.py`, `tests/integration/__init__.py`, `tests/contract/__init__.py`
- [x] T003 [P] Configure `pyproject.toml` with ruff, mypy, and pytest settings (tool.ruff, tool.mypy, tool.pytest.ini_options with asyncio_mode="auto" and markers for integration)
- [x] T004 [P] Create `.gitignore` with Python defaults, `.env`, `__pycache__/`, `.mypy_cache/`, `.pytest_cache/`, `*.egg-info/`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

### Tests for Foundational Phase

- [x] T005 [P] Write unit tests for configuration loading in `tests/unit/test_config.py` — test env var reading, missing required vars raise `ConfigurationError`, default values, type coercion
- [x] T006 [P] Write unit tests for custom exception hierarchy in `tests/unit/test_errors.py` — test `DutyAgentError`, `ConfigurationError`, `PagerDutyAPIError`, `IncidentNotFoundError`, `RateLimitError`, `NewRelicAPIError`, `NRQLQueryError`, `ReportGenerationError` each have `user_message` property
- [x] T007 [P] Write unit tests for HTTP utilities in `tests/unit/test_http_utils.py` — test client creation with configured timeouts, retry on 429/502/503/504, exponential backoff, max retries respected
- [x] T008 [P] Write unit tests for formatting utilities in `tests/unit/test_formatting.py` — test timestamp formatting to human-readable strings, Markdown table generation, consistent date format across all outputs
- [x] T009 [P] Write unit tests for service mapping in `tests/unit/test_service_mapping.py` — test load from JSON file, pass-through for unmapped names, empty mapping, missing file handled gracefully

### Implementation for Foundational Phase

- [x] T010 Implement configuration module in `duty_agent/config.py` — load all env vars per data-model.md Configuration Entity, validate required vars present, raise `ConfigurationError` with user-facing message naming missing var(s)
- [x] T011 [P] Implement custom exception hierarchy in `duty_agent/utils/errors.py` — `DutyAgentError` base with `user_message` property, subclasses `ConfigurationError`, `PagerDutyAPIError` (with `IncidentNotFoundError`, `RateLimitError`), `NewRelicAPIError` (with `NRQLQueryError`), `ReportGenerationError` per research.md Decision 7
- [x] T012 [P] Implement HTTP utility module in `duty_agent/utils/http.py` — factory function to create `httpx.AsyncClient` with configured connect/read timeouts, `tenacity` retry decorator for transient errors (429, 502, 503, 504, `ConnectError`, `ReadTimeout`), exponential backoff 1s→2s→4s, max 3 retries per research.md Decision 8
- [x] T013 [P] Implement formatting utilities in `duty_agent/utils/formatting.py` — `format_timestamp()` for human-readable ISO 8601, `format_markdown_table()` helper, `format_duration()` for time deltas
- [x] T014 Implement service name mapping in `duty_agent/service_mapping.py` — load `service_mapping.json` from `SERVICE_MAPPING_PATH` env var, `resolve_service_name(pd_name: str) -> str` with pass-through fallback, handle missing file gracefully per research.md Decision 6

**Checkpoint**: Foundation ready — all shared infrastructure verified. User story implementation can now begin.

---

## Phase 3: User Story 1 — Retrieve Incident Details from PagerDuty (Priority: P1) 🎯 MVP

**Goal**: Given a PagerDuty incident ID, retrieve and present incident details (title, severity, status, timestamps, responders, services, timeline) as a structured Markdown report.

**Independent Test**: Provide a valid PagerDuty incident ID → receive a Markdown report with all key incident fields. Provide an invalid ID → receive a clear error message.

### Tests for User Story 1

- [x] T015 [P] [US1] Write unit tests for PagerDuty Pydantic models in `tests/unit/test_pagerduty_models.py`
- [x] T016 [P] [US1] Write unit tests for PagerDuty client in `tests/unit/test_pagerduty_client.py`
- [x] T017 [P] [US1] Write MCP contract test for `get_incident_details` tool in `tests/contract/test_mcp_tools.py`

### Implementation for User Story 1

- [x] T018 [P] [US1] Implement PagerDuty Pydantic models in `duty_agent/models/pagerduty.py`
- [x] T019 [US1] Implement PagerDuty client in `duty_agent/services/pagerduty_client.py`
- [x] T020 [US1] Implement incident details Markdown formatter in `duty_agent/utils/formatting.py`
- [x] T021 [US1] Implement `get_incident_details` MCP tool in `duty_agent/server.py`

**Checkpoint**: User Story 1 is complete. `get_incident_details` tool works end-to-end with mocked PagerDuty data. Can be tested independently.

---

## Phase 4: User Story 2 — Retrieve Related Logs from New Relic (Priority: P2)

**Goal**: Using incident metadata (impacted services, time window), query New Relic for related logs, error traces, and performance metrics. Present alongside PagerDuty data.

**Independent Test**: Provide an incident ID with known impacted services → receive New Relic observability data (logs, error traces, metrics) for the correct time window. When NR is unavailable → graceful degradation with PD-only data.

### Tests for User Story 2

- [x] T022 [P] [US2] Write unit tests for New Relic Pydantic models in `tests/unit/test_newrelic_models.py` — test `ObservabilityData`, `LogEntry`, `ErrorTrace`, `MetricSample` creation, validation (data_completeness enum, time ordering, error_rate range 0-100), empty lists
- [x] T023 [P] [US2] Write unit tests for New Relic client in `tests/unit/test_newrelic_client.py` — mock httpx with respx: test `query_logs()`, `query_error_traces()`, `query_metrics()` with NerdGraph GraphQL response parsing, NRQL query construction with correct time window and service names, per-type result caps, GraphQL error handling, NR unavailable → raises `NewRelicAPIError`

### Implementation for User Story 2

- [x] T024 [P] [US2] Implement New Relic Pydantic models in `duty_agent/models/newrelic.py` — `ObservabilityData`, `LogEntry`, `ErrorTrace`, `MetricSample` with validators per data-model.md
- [x] T025 [US2] Implement New Relic client in `duty_agent/services/newrelic_client.py` — `NewRelicClient` class with `query_logs(services, start, end) -> list[LogEntry]`, `query_error_traces(services, start, end) -> list[ErrorTrace]`, `query_metrics(services, start, end) -> list[MetricSample]`, `get_observability_data(services, start, end) -> ObservabilityData`; builds NRQL queries per research.md Decision 4, posts to NerdGraph endpoint, applies result caps from config

**Checkpoint**: New Relic client works end-to-end with mocked NerdGraph responses. Observability data models validated.

---

## Phase 5: User Story 3 — Generate Comprehensive Incident Report (Priority: P3)

**Goal**: Combine PagerDuty incident details and New Relic observability data into a single consolidated Markdown report with clearly labeled sections.

**Independent Test**: Provide an incident ID → receive a single report with Incident Overview, Timeline, Observability Data (logs, errors, metrics), and status. When NR data is unavailable → report renders with PD sections and observability marked as unavailable.

### Tests for User Story 3

- [x] T026 [P] [US3] Write unit tests for report Pydantic models in `tests/unit/test_report_models.py` — test `IncidentReport` creation with full data, PD-only data (observability=None), data_sources list, generated_at timestamp
- [x] T027 [P] [US3] Write unit tests for report builder in `tests/unit/test_report_builder.py` — test `build_report()` with full PD+NR data, PD-only (graceful degradation), empty observability lists, time window calculation (created_at - 15min buffer), progress reporting calls
- [x] T028 [P] [US3] Write MCP contract test for `get_incident_report` tool in `tests/contract/test_mcp_tools.py` — test tool registered, returns consolidated Markdown with all sections, degraded response when NR unavailable per contracts/tools.md Tool 2

### Implementation for User Story 3

- [x] T029 [P] [US3] Implement report Pydantic models in `duty_agent/models/report.py` — `IncidentReport` and `Recommendation` per data-model.md
- [x] T030 [US3] Implement report builder in `duty_agent/services/report_builder.py` — `ReportBuilder` class with `build_report(incident_id: str, ctx: Context) -> IncidentReport`: orchestrates PagerDuty client + New Relic client, calculates time window with 15-min buffer, applies service name mapping, handles NR failures with graceful degradation, reports progress via `ctx.report_progress()`
- [x] T031 [US3] Implement report Markdown formatter in `duty_agent/utils/formatting.py` — add `format_incident_report(report: IncidentReport) -> str` producing the full consolidated Markdown with Overview, Responders, Timeline, Observability Data (Logs/Error Traces/Metrics tables), data completeness indicator, degradation notices
- [x] T032 [US3] Register `get_incident_report` MCP tool in `duty_agent/server.py` — `@mcp.tool()` for `get_incident_report(incident_id: str, ctx: Context) -> str`, validates ID, calls report builder, formats and returns Markdown per contracts/tools.md Tool 2

**Checkpoint**: User Stories 1, 2, AND 3 work independently. Full consolidated report generated with PD + NR data or PD-only degraded mode.

---

## Phase 6: User Story 4 — Analyze Incident and Generate Recommendations (Priority: P4)

**Goal**: Analyze collected incident data to identify contributing factors, assess confidence, and generate actionable recommendations tailored to incident status.

**Independent Test**: Provide an incident ID → receive analysis with contributing factors, confidence assessment, and ≥3 actionable recommendations. For an ongoing incident → resolution-focused recs. For a resolved incident → prevention-focused recs. With insufficient data → low-confidence assessment with limitations stated.

### Tests for User Story 4

- [x] T033 [P] [US4] Write unit tests for analyzer in `tests/unit/test_analyzer.py` — test `analyze()` with full data (high confidence, ≥3 recommendations), PD-only data (low confidence), ongoing vs resolved incident status → different recommendation categories, error spike detection, latency increase detection, escalation pattern analysis, insufficient data → limitations stated
- [x] T034 [P] [US4] Write MCP contract test for `analyze_incident` tool in `tests/contract/test_mcp_tools.py` — test tool registered, returns Markdown with Summary, Contributing Factors, Confidence Assessment, Recommendations sections per contracts/tools.md Tool 3

### Implementation for User Story 4

- [x] T035 [US4] Implement incident analyzer in `duty_agent/services/analyzer.py` — `IncidentAnalyzer` class with `analyze(report: IncidentReport) -> tuple[str, list[Recommendation]]`: pattern detection (error spikes, latency, escalations, time-to-ack/resolve), confidence assessment based on data completeness, recommendation generation tailored to status (`triggered`/`acknowledged` → resolution, `resolved` → prevention), minimum 3 recommendations when both PD+NR data available (SC-005)
- [x] T036 [US4] Implement analysis Markdown formatter in `duty_agent/utils/formatting.py` — add `format_analysis(summary: str, recommendations: list[Recommendation], confidence: str, data_completeness: str) -> str` producing the Analysis/Recommendations Markdown per contracts/tools.md Tool 3
- [x] T037 [US4] Register `analyze_incident` MCP tool in `duty_agent/server.py` — `@mcp.tool()` for `analyze_incident(incident_id: str, ctx: Context) -> str`, builds report via report builder, runs analyzer, formats and returns Markdown

**Checkpoint**: All 4 user stories complete. All 3 MCP tools functional and independently testable.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Integration tests, documentation, cleanup, and validation across all stories

- [x] T038 [P] Write integration test for PagerDuty client against live API in `tests/integration/test_pagerduty_integration.py` — marked `@pytest.mark.integration`, uses real `PAGERDUTY_API_TOKEN`, tests `get_incident()` and `get_log_entries()` with a known incident ID. Assert response time < 5s (SC-001) and invalid-ID error < 3s (SC-007)
- [x] T039 [P] Write integration test for New Relic client against live API in `tests/integration/test_newrelic_integration.py` — marked `@pytest.mark.integration`, uses real `NEWRELIC_API_KEY` and `NEWRELIC_ACCOUNT_ID`, tests `query_logs()`, `query_error_traces()`, `query_metrics()` with a known service name and time window. Assert NR correlation completes < 30s (SC-002)
- [x] T040 Add `__main__.py` entry point in `duty_agent/__main__.py` — enables `python -m duty_agent` to start the MCP server
- [x] T041 [P] Create shared test fixtures in `tests/conftest.py` — sample PagerDuty API response JSON, sample NerdGraph response JSON, factory functions for `Incident`, `ObservabilityData`, `IncidentReport` test objects, respx mock fixtures
- [x] T042 [P] Add module-level docstrings to all source files and update `duty_agent/__init__.py` with package metadata (version, description)
- [x] T043 Run full test suite with coverage (`uv run pytest --cov=duty_agent --cov-report=term-missing`), verify ≥80% line coverage, run `ruff check duty_agent/ tests/` and `mypy duty_agent/` — fix any issues
- [x] T044 [P] Write performance/degradation timing tests in `tests/unit/test_performance.py` — using respx mocks: assert `get_incident_report` with mocked NR timeout returns PD-only report within 15s (SC-006), assert full report assembly completes within 60s budget (SC-003), assert invalid-ID validation returns within 3s (SC-007)
- [x] T045 Validate quickstart.md end-to-end — follow all steps from scratch, confirm server starts, confirm MCP tools respond correctly

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion — **BLOCKS all user stories**
- **User Story 1 (Phase 3)**: Depends on Foundational (Phase 2)
- **User Story 2 (Phase 4)**: Depends on Foundational (Phase 2) — can run in parallel with US1
- **User Story 3 (Phase 5)**: Depends on US1 (Phase 3) AND US2 (Phase 4) — requires both PD client and NR client
- **User Story 4 (Phase 6)**: Depends on US3 (Phase 5) — requires report builder
- **Polish (Phase 7)**: Depends on all user stories being complete

### User Story Dependencies

```text
Phase 1: Setup
    ↓
Phase 2: Foundational ──── BLOCKS ALL ────
    ↓                                      ↓
Phase 3: US1 (PD details)     Phase 4: US2 (NR data)
    ↓                                      ↓
    └────── both required ────────────────→↓
                                           ↓
                              Phase 5: US3 (Report)
                                           ↓
                              Phase 6: US4 (Analysis)
                                           ↓
                              Phase 7: Polish
```

### Within Each User Story

1. Tests MUST be written and FAIL before implementation (TDD per constitution)
2. Models before services
3. Services before MCP tool registration
4. Formatting before tool registration (tools use formatters)
5. Story complete before moving to dependent stories

### Parallel Opportunities

- **Phase 1**: T003 and T004 can run in parallel
- **Phase 2 Tests**: T005, T006, T007, T008, T009 can ALL run in parallel
- **Phase 2 Impl**: T011, T012, T013 can run in parallel (T010 and T014 have minor cross-deps)
- **Phase 3 & 4**: US1 tests (T015-T017) and US2 tests (T022-T023) can run in parallel after Phase 2
- **Phase 3 & 4**: US1 models (T018) and US2 models (T024) can run in parallel
- **Within any story**: All tasks marked [P] can run in parallel
- **Phase 7**: T038, T039, T040, T041, T042, T044 can all run in parallel

---

## Parallel Example: User Story 1

```bash
# Launch all US1 tests together (should fail — TDD):
Task T015: "Unit tests for PagerDuty models in tests/unit/test_pagerduty_models.py"
Task T016: "Unit tests for PagerDuty client in tests/unit/test_pagerduty_client.py"
Task T017: "MCP contract test for get_incident_details in tests/contract/test_mcp_tools.py"

# Then implement model (standalone):
Task T018: "PagerDuty models in duty_agent/models/pagerduty.py"

# Then implement dependent tasks sequentially:
Task T019: "PagerDuty client in duty_agent/services/pagerduty_client.py"  (depends on T018)
Task T020: "Incident details formatter in duty_agent/utils/formatting.py" (depends on T018)
Task T021: "get_incident_details MCP tool in duty_agent/server.py"        (depends on T019, T020)
```

---

## Parallel Example: Phases 3 & 4 (US1 + US2 in parallel)

```bash
# After Phase 2 completes, these can run in parallel on different files:

# Developer A: User Story 1
Task T015-T017: US1 tests (parallel)
Task T018: PD models
Task T019: PD client
Task T020: Formatting
Task T021: MCP tool

# Developer B: User Story 2
Task T022-T023: US2 tests (parallel)
Task T024: NR models
Task T025: NR client
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL — blocks all stories)
3. Complete Phase 3: User Story 1 (`get_incident_details` tool)
4. **STOP and VALIDATE**: Test `get_incident_details` with a real PagerDuty incident ID
5. Deploy/demo if ready — this alone is a useful PagerDuty incident viewer

### Incremental Delivery

1. **Setup + Foundational** → Foundation ready
2. **Add US1** → `get_incident_details` works → Deploy/Demo (MVP!)
3. **Add US2** → New Relic client works → Internal milestone
4. **Add US3** → `get_incident_report` works → Deploy/Demo (consolidated reports)
5. **Add US4** → `analyze_incident` works → Deploy/Demo (full agent with analysis)
6. **Polish** → Integration tests, docs, coverage → Production-ready

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1 (PagerDuty details)
   - Developer B: User Story 2 (New Relic data)
3. When both complete:
   - Developer A or B: User Story 3 (Report builder)
4. Then: User Story 4 (Analyzer)
5. Then: Polish phase

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- TDD enforced: Write tests → confirm fail → implement → confirm pass → refactor
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- US3 depends on both US1 and US2 because the report builder needs both PD client and NR client
- US4 depends on US3 because the analyzer consumes the IncidentReport model
