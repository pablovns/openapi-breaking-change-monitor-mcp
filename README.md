# `openapi-breaking-change-monitor` — Remote MCP Server & n8n Automation Kit

Open-source configuration, n8n workflow template, and Official MCP Registry manifest for **OpenAPI & Swagger Breaking-Change Monitor (API + MCP)** — a lightweight HTTP/JSON/YAML Apify Actor with Pay-Per-Event billing and zero Playwright overhead.

- **Apify Store:** https://apify.com/pablovns/openapi-breaking-change-monitor
- **Actor ID:** `7fL6s05kKQK10iyg2` (`pablovns/openapi-breaking-change-monitor`)
- **Remote MCP Endpoint:** `https://pablovns--openapi-breaking-change-monitor.apify.actor/mcp`
- **MCP Registry Name:** `io.github.pablovns/openapi-breaking-change-monitor`

Catch breaking changes, deprecations, and schema drift across **OpenAPI 3.0.x / 3.1.x** and **Swagger 2.0** specs (JSON or YAML) before they break production integrations — from scheduled n8n workflows or directly inside Claude Desktop, Cursor, and Windsurf via MCP.

---

## Features

- **Dual-Mode (Batch + Standby MCP):** One service powering scheduled n8n runs (`run-sync-get-dataset-items`) and real-time Streamable HTTP MCP calls (`/mcp`).
- **OpenAPI 3.0 / 3.1 + Swagger 2.0 (JSON & YAML):** Internal `$ref` resolution (`components/schemas`, `definitions`, `allOf`, nullable unions).
- **Diff Mode & Snapshot Mode:** Compare `baseline` vs `current` specs, or audit a single spec with a canonical SHA-256 `snapshotHash` and `previousSnapshotHash` drift detection.
- **Deterministic Rules with Migration Hints:** Classifies every change as `BREAKING` (`CRITICAL` / `HIGH`), `DEPRECATION` (`MEDIUM`), or `NON_BREAKING` (`LOW`).
- **SSRF-Safe URL Fetching:** Blocks private, loopback, and metadata IPs (IPv4 & IPv6), validates redirects manually, enforces a 5 MB cap, and retries safely on `429`/`5xx`.
- **Fair Pay-Per-Event Billing:** Zero charge on HTTP failures, SSRF blocks, or invalid specifications.

---

## Quick Start — Remote MCP Server

**MCP Endpoint:** `https://pablovns--openapi-breaking-change-monitor.apify.actor/mcp`  
**MCP Tool Name:** `check_openapi_diff`  
**Health Check:** `GET https://pablovns--openapi-breaking-change-monitor.apify.actor/health`

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "openapi-breaking-change-monitor": {
      "url": "https://pablovns--openapi-breaking-change-monitor.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "openapi-breaking-change-monitor": {
      "url": "https://pablovns--openapi-breaking-change-monitor.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

### n8n MCP Client Tool Node

1. Add an **MCP Client Tool** node inside your AI Agent workflow.
2. Set **Transport** to `HTTP Streamable`.
3. Set **Endpoint** to `https://pablovns--openapi-breaking-change-monitor.apify.actor/mcp`.
4. Add **HTTP Header Auth** with `Authorization: Bearer <YOUR_APIFY_API_TOKEN>`.
5. Select tool `check_openapi_diff`.

---

## API Input & Output Schema

### Input JSON (Diff + Snapshot Batch)

```json
{
  "comparisons": [
    {
      "name": "Payments API",
      "baselineUrl": "https://example.com/specs/payments-v1.yaml",
      "currentUrl": "https://example.com/specs/payments-v2.yaml"
    },
    {
      "name": "Petstore API",
      "currentUrl": "https://petstore3.swagger.io/api/v3/openapi.json"
    }
  ],
  "timeoutMs": 12000
}
```

*(Also accepts root-level `apiName`, `baselineUrl`/`baselineSpec`, `currentUrl`/`currentSpec`, and `previousSnapshotHash`.)*

### Output Item JSON

```json
{
  "apiName": "Payments API",
  "success": true,
  "error": null,
  "specFormat": "openapi-3.x",
  "specVersion": "3.0.3",
  "mode": "diff",
  "hasBreakingChanges": true,
  "breakingCount": 1,
  "deprecationCount": 0,
  "nonBreakingCount": 1,
  "severity": "HIGH",
  "snapshotHash": "7f3c9d0e...a812",
  "baselineHash": "12a4be99...90ff",
  "changedFromPreviousHash": true,
  "summary": "1 breaking, 0 deprecation(s), and 1 non-breaking change(s) detected across 2 endpoint(s).",
  "changes": [
    {
      "path": "/charges",
      "method": "POST",
      "category": "BREAKING",
      "severity": "HIGH",
      "changeType": "REQUEST_REQUIRED_FIELD_ADDED",
      "location": "requestBody.idempotencyKey",
      "before": null,
      "after": { "required": true, "types": ["string"] },
      "migrationHint": "Add required field \"idempotencyKey\" to requests at requestBody."
    }
  ],
  "endpointCount": 2,
  "checkedAt": "2026-12-28T17:00:00.000Z"
}
```

---

## Transparent Pay-Per-Event Pricing

| Event | Mode | Base Price (USD) | Billing Protection |
|---|---|---:|---|
| `spec-diff-checked` | Batch API / n8n HTTP node | `$0.02` / valid audit | Zero charge on HTTP errors, SSRF blocks, or invalid specs |
| `mcp-tool-call` | Remote MCP (`/mcp`) | `$0.02` / successful call | Charged once only when at least one audit succeeds |

---

## Free n8n Workflow (Lite)

Import [`n8n/workflow-lite.json`](./n8n/workflow-lite.json) into your n8n instance to run automated daily API contract monitoring:

1. **Daily OpenAPI Contract Schedule** — triggers automatically every day.
2. **Define Monitored OpenAPI Watchlist** — preconfigured with `pablovns~openapi-breaking-change-monitor` and example diff/snapshot entries.
3. **Query OpenAPI Monitor on Apify** — calls `POST https://api.apify.com/v2/acts/{{ $json.actorId }}/run-sync-get-dataset-items` via **HTTP Header Auth**.
4. **Classify Contract Drift and Build Digest** — aggregates severities, handles fetch errors safely, and builds both Slack Markdown and plain-text Executive Digest with `migrationHint` and `snapshotHash`.
5. **Route Breaking Changes or Deprecations** — modern IF v2 check on `breakingCount > 0 || deprecationCount > 0`.
6. **Format Breaking-Change Alert** *(True branch)* — ready to connect to Slack, Email, Jira, or Linear.
7. **Log Clean API Contract Audit** *(False branch)* — emits a timestamped clean audit record with current `snapshotHashes`.

*(The downloadable `n8n/workflow-lite.json` contains zero hardcoded tokens, personal credential IDs, or tracking links.)*

---

## License

MIT
