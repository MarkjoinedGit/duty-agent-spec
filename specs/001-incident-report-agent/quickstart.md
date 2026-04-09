# Quickstart: Incident Report Agent

**Branch**: `001-incident-report-agent` | **Date**: 2026-04-08

## Prerequisites

- **Python 3.11+** installed
- **uv** package manager ([install guide](https://docs.astral.sh/uv/getting-started/installation/))
- **PagerDuty** account with a REST API v2 token (read-only access sufficient)
- **New Relic** account with a User API key and account ID

---

## 1. Project Setup

```bash
# From the repository root
cd duty-agent

# Initialize the Python project (if not already done)
uv init --name duty-agent --python ">=3.11"

# Add production dependencies
uv add "mcp[cli]" httpx pydantic tenacity

# Add development dependencies
uv add --dev pytest pytest-asyncio pytest-cov respx ruff mypy
```

---

## 2. Environment Variables

Create a `.env` file in the project root (or export variables in your shell). **Do not commit this file.**

```bash
# Required — PagerDuty
PAGERDUTY_API_TOKEN=your_pagerduty_api_token_here

# Required — New Relic
NEWRELIC_API_KEY=NRAK-your_newrelic_api_key_here
NEWRELIC_ACCOUNT_ID=your_account_id_here

# Optional — New Relic region (default: US)
NEWRELIC_REGION=US

# Optional — Result caps
LOG_RESULT_CAP=50
ERROR_TRACE_CAP=50
METRIC_SERIES_CAP=10

# Optional — Timeouts
CONNECT_TIMEOUT=10
READ_TIMEOUT=30
MAX_RETRIES=3

# Optional — Service name mapping file
SERVICE_MAPPING_PATH=./service_mapping.json
```

Add `.env` to `.gitignore`:
```bash
echo ".env" >> .gitignore
```

---

## 3. Service Name Mapping (Optional)

If your PagerDuty service names differ from New Relic entity names, create a `service_mapping.json` file:

```json
{
  "EC2 Monitoring Service": "ec2-monitoring-service",
  "API Gateway": "api-gateway-prod"
}
```

Set the `SERVICE_MAPPING_PATH` environment variable to point to this file. If no mapping file is provided, PagerDuty service names are passed through as-is to New Relic queries.

---

## 4. Running the MCP Server

### Via uv (recommended for development)

```bash
uv run mcp run duty_agent/server.py
```

### Via Python directly

```bash
uv run python -m duty_agent.server
```

The server starts on **stdio** transport by default — it reads JSON-RPC messages from stdin and writes responses to stdout. It is designed to be launched by an MCP client.

---

## 5. MCP Client Configuration

### Claude Desktop

Add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "duty-agent": {
      "command": "uv",
      "args": ["run", "--directory", "/path/to/duty-agent", "mcp", "run", "duty_agent/server.py"],
      "env": {
        "PAGERDUTY_API_TOKEN": "your_token",
        "NEWRELIC_API_KEY": "NRAK-your_key",
        "NEWRELIC_ACCOUNT_ID": "your_account_id"
      }
    }
  }
}
```

### VS Code (GitHub Copilot)

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "duty-agent": {
      "command": "uv",
      "args": ["run", "--directory", "${workspaceFolder}", "mcp", "run", "duty_agent/server.py"],
      "env": {
        "PAGERDUTY_API_TOKEN": "${env:PAGERDUTY_API_TOKEN}",
        "NEWRELIC_API_KEY": "${env:NEWRELIC_API_KEY}",
        "NEWRELIC_ACCOUNT_ID": "${env:NEWRELIC_ACCOUNT_ID}"
      }
    }
  }
}
```

---

## 6. Running Tests

```bash
# Run all unit tests
uv run pytest tests/unit/ -v

# Run with coverage
uv run pytest tests/unit/ --cov=duty_agent --cov-report=term-missing

# Run integration tests (requires real API credentials)
uv run pytest tests/integration/ -v -m integration

# Run all tests
uv run pytest -v --cov=duty_agent --cov-report=term-missing
```

---

## 7. Linting & Type Checking

```bash
# Lint
uv run ruff check duty_agent/ tests/

# Format
uv run ruff format duty_agent/ tests/

# Type check
uv run mypy duty_agent/
```

---

## 8. Available MCP Tools

Once the server is running and connected to an MCP client, the following tools are available:

| Tool | Description | Example Prompt |
|------|-------------|---------------|
| `get_incident_details` | Quick PagerDuty incident summary with timeline | "Get details for incident PABC123" |
| `get_incident_report` | Full report with PagerDuty + New Relic data | "Generate an incident report for PABC123" |
| `analyze_incident` | Analysis with contributing factors & recommendations | "Analyze incident PABC123 and give me recommendations" |
