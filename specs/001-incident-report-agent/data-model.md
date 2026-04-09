# Data Model: Incident Report Agent

**Branch**: `001-incident-report-agent` | **Date**: 2026-04-08

All models use **Pydantic v2** (`pydantic >= 2.0`). Field types use standard Python type hints. Optional fields default to `None`. All models are immutable (`frozen=True`) unless noted.

---

## Entity: Incident

**Source**: PagerDuty REST API `GET /incidents/{id}`  
**Module**: `duty_agent/models/pagerduty.py`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | `str` | ✅ | PagerDuty incident ID (e.g., `PABC123`) |
| `title` | `str` | ✅ | Incident title |
| `description` | `str \| None` | ❌ | Incident description (may be empty) |
| `severity` | `str` | ✅ | Severity level: `critical`, `high`, `warning`, `info` |
| `status` | `str` | ✅ | Current status: `triggered`, `acknowledged`, `resolved` |
| `urgency` | `str` | ✅ | Urgency: `high`, `low` |
| `created_at` | `datetime` | ✅ | Incident creation timestamp (ISO 8601) |
| `acknowledged_at` | `datetime \| None` | ❌ | First acknowledgment timestamp |
| `resolved_at` | `datetime \| None` | ❌ | Resolution timestamp |
| `escalation_policy_name` | `str \| None` | ❌ | Name of the escalation policy |
| `responders` | `list[Responder]` | ✅ | List of assigned/involved responders (may be empty) |
| `impacted_services` | `list[ImpactedService]` | ✅ | List of impacted services (may be empty) |
| `html_url` | `str \| None` | ❌ | Link to incident in PagerDuty web UI |

**Validation Rules**:
- `id`: Must match pattern `^[A-Za-z0-9]+$`.
- `severity`: Must be one of `critical`, `high`, `warning`, `info`.
- `status`: Must be one of `triggered`, `acknowledged`, `resolved`.
- `urgency`: Must be one of `high`, `low`.
- `resolved_at`: If present, must be ≥ `created_at`.
- `acknowledged_at`: If present, must be ≥ `created_at`.

---

## Entity: Responder

**Source**: Embedded in PagerDuty incident `assignments` / `acknowledgements` arrays  
**Module**: `duty_agent/models/pagerduty.py`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `str` | ✅ | Responder display name |
| `role` | `str` | ✅ | Role in the incident: `assignee`, `acknowledger`, `resolver` |
| `timestamp` | `datetime` | ✅ | When this responder took the action |

**Validation Rules**:
- `role`: Must be one of `assignee`, `acknowledger`, `resolver`.

---

## Entity: ImpactedService

**Source**: Embedded in PagerDuty incident `service` field  
**Module**: `duty_agent/models/pagerduty.py`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | `str` | ✅ | PagerDuty service ID |
| `name` | `str` | ✅ | PagerDuty service name |
| `newrelic_entity_name` | `str \| None` | ❌ | Mapped New Relic entity name (from service mapping) |

**Relationships**:
- Referenced by `Incident.impacted_services`.
- `newrelic_entity_name` is populated by the service mapping lookup (see `service_mapping.py`). If no mapping exists, it defaults to `name` (pass-through).

---

## Entity: IncidentTimelineEntry

**Source**: PagerDuty REST API `GET /incidents/{id}/log_entries`  
**Module**: `duty_agent/models/pagerduty.py`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | `str` | ✅ | Log entry ID |
| `timestamp` | `datetime` | ✅ | Event timestamp (ISO 8601) |
| `event_type` | `str` | ✅ | Event type: `trigger`, `acknowledge`, `escalate`, `annotate`, `resolve`, `other` |
| `actor_name` | `str \| None` | ❌ | Name of the person or system that performed the action |
| `description` | `str` | ✅ | Human-readable description of the event |
| `channel_type` | `str \| None` | ❌ | How the event was created (e.g., `web_trigger`, `api`, `auto`) |

**Validation Rules**:
- `event_type`: Must be one of `trigger`, `acknowledge`, `escalate`, `annotate`, `resolve`, `other`.

---

## Entity: ObservabilityData

**Source**: New Relic NerdGraph API (NRQL queries against `Log`, `TransactionError`, `Transaction` event types)  
**Module**: `duty_agent/models/newrelic.py`

This entity is a **container** for three sub-entities representing the three data types retrieved from New Relic.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `logs` | `list[LogEntry]` | ✅ | Log entries from New Relic (may be empty) |
| `error_traces` | `list[ErrorTrace]` | ✅ | Error trace entries (may be empty) |
| `metrics` | `list[MetricSample]` | ✅ | Performance metric data points (may be empty) |
| `query_time_start` | `datetime` | ✅ | Start of the query window (incident trigger - 15min) |
| `query_time_end` | `datetime` | ✅ | End of the query window (resolution or current time) |
| `queried_services` | `list[str]` | ✅ | New Relic entity names queried |
| `data_completeness` | `str` | ✅ | One of: `full`, `partial`, `none` |

### Sub-Entity: LogEntry

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `timestamp` | `datetime` | ✅ | Log entry timestamp |
| `message` | `str` | ✅ | Log message content |
| `level` | `str \| None` | ❌ | Log level (e.g., `ERROR`, `WARN`, `INFO`) |
| `service_name` | `str \| None` | ❌ | Originating service name |

### Sub-Entity: ErrorTrace

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `timestamp` | `datetime` | ✅ | Error timestamp |
| `error_class` | `str` | ✅ | Exception class name (e.g., `NullPointerException`) |
| `error_message` | `str` | ✅ | Error message |
| `transaction_name` | `str \| None` | ❌ | Transaction/endpoint where error occurred |
| `app_name` | `str \| None` | ❌ | Application name in New Relic |

### Sub-Entity: MetricSample

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `timestamp` | `datetime` | ✅ | Time bucket start |
| `app_name` | `str` | ✅ | Application name |
| `avg_duration` | `float \| None` | ❌ | Average response time (seconds) |
| `request_count` | `int \| None` | ❌ | Number of requests in the time bucket |
| `error_rate` | `float \| None` | ❌ | Error rate as a percentage (0-100) |

**Validation Rules**:
- `data_completeness`: Must be one of `full`, `partial`, `none`.
- `query_time_start` must be < `query_time_end`.
- `error_rate`: If present, must be between 0 and 100.

---

## Entity: IncidentReport

**Source**: Generated by `report_builder.py` from `Incident` + `ObservabilityData`  
**Module**: `duty_agent/models/report.py`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `incident` | `Incident` | ✅ | PagerDuty incident details |
| `timeline` | `list[IncidentTimelineEntry]` | ✅ | Chronological incident events |
| `observability` | `ObservabilityData \| None` | ❌ | New Relic data (None if NR unavailable) |
| `generated_at` | `datetime` | ✅ | Report generation timestamp |
| `data_sources` | `list[str]` | ✅ | Sources used: `["pagerduty"]` or `["pagerduty", "newrelic"]` |

**Note**: This model is `frozen=False` because it is assembled incrementally by `report_builder.py`. Set to frozen after assembly via `.model_copy()` if immutability is desired downstream.

**Relationships**:
- Contains one `Incident` (1:1).
- Contains zero or more `IncidentTimelineEntry` (1:N).
- Contains zero or one `ObservabilityData` (1:0..1).
- Consumed by `analyzer.py` to produce `Recommendation` entities.

---

## Entity: Recommendation

**Source**: Generated by `analyzer.py` from `IncidentReport`  
**Module**: `duty_agent/models/report.py`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `action` | `str` | ✅ | What to do |
| `rationale` | `str` | ✅ | Why it may help |
| `priority` | `str` | ✅ | Priority: `critical`, `high`, `medium`, `low` |
| `category` | `str` | ✅ | Category: `resolution` (for ongoing) or `prevention` (for resolved) |

**Validation Rules**:
- `priority`: Must be one of `critical`, `high`, `medium`, `low`.
- `category`: Must be one of `resolution`, `prevention`.

---

## Entity Relationship Diagram

```text
Incident (1) ──── has many ──── Responder (N)
    │
    ├── has many ──── ImpactedService (N) ──── maps to ──── New Relic entity name
    │
    ├── has many ──── IncidentTimelineEntry (N)
    │
    └── feeds into ──── IncidentReport (1)
                              │
                              ├── contains ──── ObservabilityData (0..1)
                              │                      ├── LogEntry (N)
                              │                      ├── ErrorTrace (N)
                              │                      └── MetricSample (N)
                              │
                              └── analyzed by ──── Recommendation (N)
```

---

## Configuration Entity

**Module**: `duty_agent/config.py` (not a Pydantic model — uses `@dataclass` or module-level constants)

| Setting | Type | Default | Env Var | Description |
|---------|------|---------|---------|-------------|
| `pagerduty_api_token` | `str` | — (required) | `PAGERDUTY_API_TOKEN` | PagerDuty REST API token |
| `newrelic_api_key` | `str` | — (required) | `NEWRELIC_API_KEY` | New Relic User API key |
| `newrelic_account_id` | `str` | — (required) | `NEWRELIC_ACCOUNT_ID` | New Relic account ID |
| `newrelic_region` | `str` | `"US"` | `NEWRELIC_REGION` | `US` or `EU` |
| `log_result_cap` | `int` | `50` | `LOG_RESULT_CAP` | Max log entries per query |
| `error_trace_cap` | `int` | `50` | `ERROR_TRACE_CAP` | Max error traces per query |
| `metric_series_cap` | `int` | `10` | `METRIC_SERIES_CAP` | Max metric time series |
| `time_buffer_minutes` | `int` | `15` | `TIME_BUFFER_MINUTES` | Minutes before incident start for NR queries |
| `connect_timeout` | `int` | `10` | `CONNECT_TIMEOUT` | HTTP connect timeout (seconds) |
| `read_timeout` | `int` | `30` | `READ_TIMEOUT` | HTTP read timeout (seconds) |
| `max_retries` | `int` | `3` | `MAX_RETRIES` | Max retry attempts for transient failures |
| `service_mapping_path` | `str \| None` | `None` | `SERVICE_MAPPING_PATH` | Path to service_mapping.json |
