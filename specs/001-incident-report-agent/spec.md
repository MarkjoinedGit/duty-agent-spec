# Feature Specification: Incident Report Agent

**Feature Branch**: `001-incident-report-agent`  
**Created**: 2026-04-07  
**Status**: Draft  
**Input**: User description: "Build an agent that, given an incident ID from PagerDuty, collects detailed information about the incident from PagerDuty, retrieves related logs/information from New Relic, provides a comprehensive incident report to the user, analyzes the incident, and generates actionable recommendations."

## Clarifications

### Session 2026-04-07

- Q: What is the agent's primary interaction model? → A: Conversational chat agent (e.g., Slack bot, Teams bot, or LLM-based chat)
- Q: When New Relic returns a large volume of data, which data types should the agent prioritize? → A: All three equally (logs, error traces, metrics) with per-type result caps
- Q: How should the agent handle credential/secret configuration for PagerDuty and New Relic? → A: Environment variables only (e.g., PAGERDUTY_API_TOKEN, NEW_RELIC_API_KEY)

## User Scenarios & Testing *(mandatory)*

<!--
  IMPORTANT: User stories should be PRIORITIZED as user journeys ordered by importance.
  Each user story/journey must be INDEPENDENTLY TESTABLE - meaning if you implement just ONE of them,
  you should still have a viable MVP (Minimum Viable Product) that delivers value.
  
  Assign priorities (P1, P2, P3, etc.) to each story, where P1 is the most critical.
  Think of each story as a standalone slice of functionality that can be:
  - Developed independently
  - Tested independently
  - Deployed independently
  - Demonstrated to users independently
-->

### User Story 1 - Retrieve Incident Details from PagerDuty (Priority: P1)

An on-call engineer receives a page and wants to quickly understand the full context of an incident. They provide the PagerDuty incident ID to the agent, and the agent retrieves comprehensive incident details — including title, description, severity, status, urgency, creation time, acknowledgment and resolution timestamps, assigned responders, escalation policy, impacted services, and the incident timeline/log entries — and presents them in a clear, structured report.

**Why this priority**: This is the foundational capability of the agent. Without the ability to retrieve and present PagerDuty incident data, no other features (log correlation, analysis, recommendations) can function. It delivers immediate value by saving the engineer from manually navigating the PagerDuty UI during a stressful incident.

**Independent Test**: Can be fully tested by providing a valid PagerDuty incident ID and verifying that the agent returns a structured report containing all key incident fields. Delivers value as a standalone incident summary tool.

**Acceptance Scenarios**:

1. **Given** a valid PagerDuty incident ID, **When** the user provides it to the agent, **Then** the agent returns a structured report containing incident title, description, severity, status, urgency, timestamps, responders, escalation policy, and impacted services.
2. **Given** a valid PagerDuty incident ID for an incident with a timeline of log entries, **When** the user provides it to the agent, **Then** the report includes a chronological timeline of key events (triggered, acknowledged, escalated, resolved).
3. **Given** an invalid or non-existent PagerDuty incident ID, **When** the user provides it to the agent, **Then** the agent returns a clear, actionable error message explaining the incident was not found and suggesting the user verify the ID.
4. **Given** the PagerDuty service is temporarily unavailable, **When** the user provides an incident ID, **Then** the agent informs the user that data retrieval failed due to a service issue and suggests retrying later.

---

### User Story 2 - Retrieve Related Logs from New Relic (Priority: P2)

After retrieving incident details from PagerDuty, the engineer wants to see related application and infrastructure logs from New Relic to understand what was happening in the system at the time of the incident. The agent uses incident metadata (impacted services, time window) to query New Relic for relevant logs, error traces, and performance metrics, then presents them alongside the PagerDuty data in the report.

**Why this priority**: Correlating observability data with incident metadata is the key differentiator that transforms the agent from a simple PagerDuty viewer into a powerful incident investigation tool. Engineers currently context-switch between PagerDuty and New Relic manually; automating this saves critical minutes during incidents.

**Independent Test**: Can be fully tested by providing an incident ID for an incident with known impacted services in New Relic, and verifying the agent returns relevant log entries, error traces, and performance metrics for the correct time window.

**Acceptance Scenarios**:

1. **Given** PagerDuty incident data with identified impacted services and a known time window, **When** the agent queries New Relic, **Then** the report includes relevant log entries from those services within the incident time window (from 15 minutes before trigger to resolution or current time).
2. **Given** PagerDuty incident data with impacted services, **When** the agent queries New Relic, **Then** the report includes error rate and response time metrics for the affected services during the incident window.
3. **Given** an incident where no matching logs or metrics exist in New Relic, **When** the agent queries New Relic, **Then** the agent clearly states that no related observability data was found and suggests possible reasons (service not instrumented, naming mismatch).
4. **Given** the New Relic service is temporarily unavailable, **When** the agent attempts to retrieve logs, **Then** the agent still presents the PagerDuty incident data (graceful degradation) and informs the user that New Relic data could not be retrieved.

---

### User Story 3 - Generate Comprehensive Incident Report (Priority: P3)

The engineer wants a single, consolidated report that combines PagerDuty incident details and New Relic observability data into a well-organized, readable document. The report should have clearly delineated sections for incident overview, timeline, observability data, and status — making it easy to share with teammates or paste into a post-incident review.

**Why this priority**: Consolidating information from multiple sources into one report is essential for incident communication and handoffs. It builds on P1 and P2 data but adds formatting, structure, and presentation value.

**Independent Test**: Can be tested by providing an incident ID and verifying the output is a single structured report with clearly labeled sections combining data from both sources.

**Acceptance Scenarios**:

1. **Given** the agent has retrieved PagerDuty incident data and New Relic observability data, **When** report generation completes, **Then** the user receives a single consolidated report with sections for: Incident Overview, Timeline, Observability Data (logs, errors, metrics), and Current Status.
2. **Given** only PagerDuty data was retrieved (New Relic data unavailable), **When** report generation completes, **Then** the report still renders with PagerDuty sections populated and the observability section clearly marked as unavailable.
3. **Given** the agent generates a report, **When** the user views it, **Then** all timestamps are displayed in a consistent, human-readable format and the report is readable without requiring knowledge of either tool's interface.

---

### User Story 4 - Analyze Incident and Generate Recommendations (Priority: P4)

After viewing the consolidated report, the engineer wants the agent to provide an intelligent analysis of the incident — identifying potential root causes based on the collected data patterns, highlighting anomalies, and generating actionable recommendations for resolution (if ongoing) or prevention (if resolved). This helps less experienced on-call engineers respond more effectively and accelerates post-incident reviews.

**Why this priority**: Analysis and recommendations add the highest "intelligence" value but depend on all prior data collection (P1, P2, P3) being functional. This is a differentiating capability that transforms the agent from a data aggregator into an advisory tool.

**Independent Test**: Can be tested by providing an incident ID for a known incident type and verifying the agent produces a plausible analysis with at least three actionable recommendations.

**Acceptance Scenarios**:

1. **Given** a consolidated incident report with both PagerDuty and New Relic data, **When** the agent performs analysis, **Then** the output includes a summary of likely contributing factors based on observed patterns (e.g., error spikes, latency increases, deployment events near the incident window).
2. **Given** an analyzed incident, **When** recommendations are generated, **Then** each recommendation includes: what to do, why it may help, and the priority/urgency of the action.
3. **Given** an incident that is still ongoing (status: triggered or acknowledged), **When** the agent generates recommendations, **Then** the recommendations focus on immediate resolution steps.
4. **Given** an incident that is resolved, **When** the agent generates recommendations, **Then** the recommendations focus on prevention, monitoring improvements, and follow-up actions.
5. **Given** insufficient data to form a confident analysis (e.g., no New Relic data, minimal PagerDuty timeline), **When** the agent performs analysis, **Then** it clearly states the limitations, provides only high-confidence observations, and avoids speculative conclusions.

---

### Edge Cases

- What happens when the user provides a PagerDuty incident ID in an unexpected format (e.g., with extra whitespace, a full URL instead of just the ID)?
- How does the system handle an incident with no impacted services listed in PagerDuty (preventing New Relic correlation)?
- What happens when the incident time window spans a very long period (e.g., days), resulting in a large volume of New Relic data? The agent applies per-type result caps to logs, error traces, and metrics equally, surfacing the most relevant entries within each category.
- How does the system handle rate limiting from either the PagerDuty or New Relic services?
- What happens when the user's credentials or tokens for PagerDuty or New Relic are expired or invalid?
- How does the system behave when an incident references services in PagerDuty that have different names in New Relic (naming mismatch)?
- What happens when multiple incidents share the same impacted services in the same time window?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST accept a PagerDuty incident ID as input from the user and validate that it is in a recognized format before attempting retrieval.
- **FR-002**: System MUST retrieve incident details from PagerDuty, including: title, description, severity, status, urgency, creation time, acknowledgment time, resolution time, assigned responders, escalation policy, and impacted services.
- **FR-003**: System MUST retrieve the incident timeline/log entries from PagerDuty showing the chronological sequence of events (trigger, acknowledgment, escalation, annotation, resolution).
- **FR-004**: System MUST use incident metadata (impacted service names and incident time window) to query New Relic for related log entries within the incident time window, extended by a 15-minute buffer before the incident trigger time.
- **FR-005**: System MUST retrieve error rate and response time metrics from New Relic for affected services during the incident window.
- **FR-005a**: System MUST treat logs, error traces, and metrics with equal priority when querying New Relic, applying configurable per-type result caps (e.g., top N log entries, top N error traces, key metrics) to control report volume when data is large.
- **FR-006**: System MUST generate a consolidated incident report combining PagerDuty incident details, timeline, and New Relic observability data into clearly labeled sections.
- **FR-007**: System MUST present all timestamps in a consistent, human-readable format throughout the report.
- **FR-008**: System MUST analyze the collected incident data and identify potential contributing factors based on observed patterns (error spikes, latency changes, deployment events).
- **FR-009**: System MUST generate actionable recommendations, where each recommendation includes: what to do, why it may help, and the priority/urgency of the action.
- **FR-010**: System MUST tailor recommendations based on incident status — resolution-focused for ongoing incidents, prevention-focused for resolved incidents.
- **FR-011**: System MUST handle invalid or non-existent incident IDs gracefully with clear, actionable error messages.
- **FR-012**: System MUST degrade gracefully when New Relic is unavailable — presenting PagerDuty data alone and informing the user about the partial result.
- **FR-013**: System MUST read PagerDuty and New Relic credentials from environment variables at startup, validate their presence before processing any request, and return a clear error message naming the missing variable(s) without exposing sensitive values.
- **FR-014**: System MUST handle rate limiting from PagerDuty and New Relic by implementing retry logic and informing the user if data retrieval is delayed.
- **FR-015**: System MUST clearly communicate analysis confidence level and state limitations when insufficient data is available to form a confident analysis.
- **FR-016**: System MUST support configurable service name mappings between PagerDuty and New Relic to handle naming mismatches.

### Key Entities

- **Incident**: The core entity representing a PagerDuty incident. Key attributes: incident ID, title, description, severity, status, urgency, creation timestamp, acknowledgment timestamp, resolution timestamp, escalation policy name, and associated service names.
- **Responder**: A person assigned to or involved in the incident. Key attributes: name, role (assignee, acknowledger, resolver), and timestamp of their action.
- **Impacted Service**: A service affected by the incident, as identified in PagerDuty. Key attributes: service name, PagerDuty service ID, and optional mapped New Relic entity name.
- **Incident Timeline Entry**: A chronological event in the incident lifecycle. Key attributes: timestamp, event type (triggered, acknowledged, escalated, annotated, resolved), actor, and description.
- **Observability Data**: Logs, error traces, and performance metrics retrieved from New Relic for the affected services within the incident time window. Key attributes: source service, timestamp, log level/type, message content, and metric values.
- **Incident Report**: The consolidated output document combining all collected data. Key attributes: report generation timestamp, sections (overview, timeline, observability, analysis, recommendations), and data completeness indicators.
- **Recommendation**: An actionable suggestion generated from incident analysis. Key attributes: description, rationale, priority/urgency, and category (resolution vs. prevention).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Users can retrieve a complete PagerDuty incident summary within 5 seconds of providing an incident ID.
- **SC-002**: The agent correlates and presents relevant New Relic data within 30 seconds for incidents affecting up to 5 services.
- **SC-003**: The consolidated incident report is generated and presented to the user within 60 seconds of initial request for a typical incident (single service, under 4 hours duration).
- **SC-004**: 90% of on-call engineers report that the consolidated report provides sufficient context to begin incident investigation without needing to open PagerDuty or New Relic directly.
- **SC-005**: The agent provides at least 3 actionable recommendations for every incident where both PagerDuty and New Relic data are available.
- **SC-006**: When either external service is unavailable, the agent still returns a partial report with available data within 15 seconds (graceful degradation).
- **SC-007**: Invalid incident IDs produce a clear, actionable error message within 3 seconds.
- **SC-008**: The agent correctly maps PagerDuty services to New Relic entities at least 95% of the time when a service name mapping is configured.

## Assumptions

- Target users are on-call engineers and incident responders with access to both PagerDuty and New Relic accounts for their organization.
- The user has valid, active credentials (API tokens) for both PagerDuty and New Relic, provided exclusively via environment variables (e.g., `PAGERDUTY_API_TOKEN`, `NEW_RELIC_API_KEY`). No other credential storage mechanism is supported in v1.
- PagerDuty and New Relic expose stable, documented interfaces that the agent can query for incident data and observability metrics respectively.
- Services impacted by an incident in PagerDuty have corresponding entities instrumented in New Relic; where names differ, the user will configure service name mappings.
- The agent operates as a conversational chat agent (e.g., Slack bot, Teams bot, or LLM-based chat interface) where the user sends a message containing the incident ID and receives the report as a chat response.
- The agent is a single-user, on-demand tool — it is invoked per incident within a chat session and does not need to handle concurrent multi-user workloads in v1.
- The incident time window for New Relic queries is defined as 15 minutes before the incident trigger time through the resolution time (or current time if unresolved).
- The analysis and recommendations feature uses pattern matching on collected data (error spikes, latency changes, timeline events) rather than machine learning models in v1.
- The agent outputs reports in a text-based format (e.g., Markdown, structured text) suitable for rendering in a chat interface and easy copy-paste into collaboration tools; graphical dashboards are out of scope for v1.
- Network connectivity to PagerDuty and New Relic services is available from the environment where the agent runs.
