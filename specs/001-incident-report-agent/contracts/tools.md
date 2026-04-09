# MCP Tool Contracts: Incident Report Agent

**Branch**: `001-incident-report-agent` | **Date**: 2026-04-08

This document defines the MCP tool interface contracts exposed by the `duty_agent` server. Each tool is registered via `@mcp.tool()` in `duty_agent/server.py`. The FastMCP framework auto-generates JSON Schema from the Python type hints.

---

## Tool 1: `get_incident_details`

**Description**: Retrieve detailed information about a PagerDuty incident, including title, severity, status, responders, impacted services, and timeline of events.

**When to use**: When the user provides a PagerDuty incident ID and wants to see what happened.

### Input Schema

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `incident_id` | `str` | ✅ | PagerDuty incident ID (e.g., `PABC123`) |

### Output

Returns a structured Markdown report containing the incident overview and timeline.

**Success response** (string — Markdown formatted):
```markdown
# Incident: {title}

## Overview
| Field | Value |
|-------|-------|
| ID | {id} |
| Status | {status} |
| Severity | {severity} |
| Urgency | {urgency} |
| Created | {created_at} |
| Acknowledged | {acknowledged_at or "—"} |
| Resolved | {resolved_at or "—"} |
| Escalation Policy | {escalation_policy_name} |
| Impacted Services | {service_names} |
| PagerDuty Link | {html_url} |

## Responders
| Name | Role | Time |
|------|------|------|
| ... | ... | ... |

## Timeline
| Time | Event | Actor | Description |
|------|-------|-------|-------------|
| ... | ... | ... | ... |
```

**Error responses**:
- Invalid incident ID format → `"Error: Invalid incident ID format '{incident_id}'. Expected alphanumeric string (e.g., PABC123). Please check the ID and try again."`
- Incident not found (404) → `"Error: Incident '{incident_id}' not found in PagerDuty. Please verify the incident ID is correct."`
- PagerDuty API unavailable → `"Error: Unable to reach PagerDuty API. Please try again in a few minutes."`
- Missing credentials → `"Error: PagerDuty API token not configured. Set the PAGERDUTY_API_TOKEN environment variable."`

### Behavior

1. Validate `incident_id` format (regex `^[A-Za-z0-9]+$`).
2. Call PagerDuty `GET /incidents/{id}?include[]=services,assignees,escalation_policies`.
3. Call PagerDuty `GET /incidents/{id}/log_entries` (paginate to retrieve all entries).
4. Parse responses into `Incident` and `list[IncidentTimelineEntry]` models.
5. Format as Markdown and return.

**Performance**: < 5 seconds for a typical incident.

---

## Tool 2: `get_incident_report`

**Description**: Generate a comprehensive incident report combining PagerDuty incident details with correlated New Relic observability data (logs, error traces, and performance metrics).

**When to use**: When the user wants a full picture of an incident including system behavior data from New Relic.

### Input Schema

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `incident_id` | `str` | ✅ | PagerDuty incident ID (e.g., `PABC123`) |

### Output

Returns a comprehensive Markdown report with PagerDuty details and New Relic observability data.

**Success response** (string — Markdown formatted):
```markdown
# Incident Report: {title}

*Generated at {timestamp} | Data sources: PagerDuty, New Relic*

## Incident Overview
[Same as get_incident_details overview section]

## Responders
[Same as get_incident_details responders section]

## Timeline
[Same as get_incident_details timeline section]

## Observability Data

*Query window: {query_time_start} → {query_time_end} | Services: {queried_services}*
*Data completeness: {data_completeness}*

### Logs ({count} entries)
| Time | Level | Service | Message |
|------|-------|---------|---------|
| ... | ... | ... | ... |

### Error Traces ({count} entries)
| Time | Error Class | Message | Transaction |
|------|------------|---------|-------------|
| ... | ... | ... | ... |

### Performance Metrics
| Time | Service | Avg Response Time | Requests | Error Rate |
|------|---------|-------------------|----------|------------|
| ... | ... | ... | ... | ... |
```

**Degraded response** (New Relic unavailable):
```markdown
# Incident Report: {title}

*Generated at {timestamp} | Data sources: PagerDuty*
*⚠️ New Relic data unavailable: {reason}*

## Incident Overview
[PagerDuty sections as normal]

## Observability Data
New Relic data could not be retrieved: {reason}.
The report contains PagerDuty data only.
```

**Error responses**: Same as `get_incident_details` plus:
- New Relic partial failure → Included in report body with `data_completeness: partial`.
- No matching NR data → Report includes "No related observability data found" message with suggestions.

### Behavior

1. Execute all steps from `get_incident_details` (retrieve PD data).
2. Extract impacted service names from `Incident.impacted_services`.
3. Apply service name mapping (PagerDuty → New Relic names).
4. Calculate query time window: `incident.created_at - 15 minutes` → `incident.resolved_at` (or now).
5. Query New Relic NerdGraph for logs, error traces, and metrics (3 NRQL queries, sequential).
6. Assemble `IncidentReport` model.
7. Format as consolidated Markdown report and return.
8. If New Relic fails: return PagerDuty-only report with degradation notice (graceful degradation).

**Performance**: < 60 seconds for a typical incident (single service, < 4h duration).

**Progress reporting**: Uses `ctx.report_progress()` to report stages:
- `1/4 Retrieving PagerDuty incident...`
- `2/4 Fetching New Relic logs...`
- `3/4 Fetching New Relic metrics and errors...`
- `4/4 Generating report...`

---

## Tool 3: `analyze_incident`

**Description**: Analyze an incident by examining PagerDuty details and New Relic observability data to identify potential contributing factors and generate actionable recommendations.

**When to use**: When the user wants intelligent analysis and recommendations after reviewing the incident report.

### Input Schema

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `incident_id` | `str` | ✅ | PagerDuty incident ID (e.g., `PABC123`) |

### Output

Returns an analysis with contributing factors and recommendations in Markdown.

**Success response** (string — Markdown formatted):
```markdown
# Incident Analysis: {title}

## Summary
{brief_summary_of_analysis}

## Contributing Factors
{numbered_list_of_identified_patterns}

## Confidence Assessment
*Analysis confidence: {high|medium|low}*
*Data completeness: {full|partial|none}*
{limitations_note_if_applicable}

## Recommendations

### {category_label} Recommendations

1. **{action}**
   Why: {rationale}
   Priority: {critical|high|medium|low}

2. **{action}**
   ...
```

**Low-confidence response** (insufficient data):
```markdown
# Incident Analysis: {title}

## Summary
Limited analysis due to insufficient data.

## Confidence Assessment
*Analysis confidence: low*
*Data completeness: {none|partial}*
*Limitations: {specific_limitations}*

## Recommendations
Only high-confidence observations are provided below.
...
```

**Error responses**: Same as `get_incident_report`.

### Behavior

1. Retrieve full incident report (same as `get_incident_report` flow).
2. Analyze patterns:
   - Error rate spikes near incident start.
   - Latency increases correlated with timeline events.
   - Frequency of specific error classes.
   - Time to acknowledge and resolve.
   - Escalation patterns.
3. Determine analysis confidence based on data availability.
4. Generate recommendations tailored to incident status:
   - **Ongoing** (`triggered`/`acknowledged`): Focus on resolution steps.
   - **Resolved**: Focus on prevention, monitoring improvements, follow-ups.
5. Each recommendation includes: action, rationale, priority.
6. Return at least 3 recommendations when both PD and NR data are available (SC-005).

**Performance**: < 60 seconds (same as full report since it builds on the same data).

---

## Tool Registration Summary

| Tool Name | Input | Primary Output | Graceful Degradation |
|-----------|-------|---------------|---------------------|
| `get_incident_details` | `incident_id: str` | Markdown (PD data only) | N/A — PD is required |
| `get_incident_report` | `incident_id: str` | Markdown (PD + NR data) | PD-only report if NR fails |
| `analyze_incident` | `incident_id: str` | Markdown (analysis + recs) | Low-confidence analysis if NR fails |

## MCP Server Configuration

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP(
    name="duty-agent",
    instructions=(
        "Incident investigation agent. Use get_incident_details for a quick PagerDuty "
        "summary. Use get_incident_report for a full report with New Relic data. "
        "Use analyze_incident for analysis and recommendations."
    ),
)
```

**Transport**: stdio (default) — launched by the MCP client (e.g., Claude Desktop, VS Code).
