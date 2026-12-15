---
schema_version: 1
id: TC-3544
title: Agentic Broker MCP Dashboard - Trend of MCP Server Usage Over Time widget reads MCP server usage
  from app_event
product: Advanced Analytics
feature: Application Events MCP Events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_mcp_event_tests.py
    name: TestMcpEventEndToEnd::test_mcp_app_trend_usage
traceability:
  covers:
  - C49061018
  jira:
  - id: ENG-1047431
    type: plan
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.022
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Agentic Broker MCP Dashboard - Trend of MCP Server Usage Over Time widget reads MCP server usage from app_event

## Preconditions

- Ingest MCP events for the tenant via the data-qe repo (raven_mcp_event_tests.py, raven-mcp-alerts-app-events.json, 11 events
- The widget's source event is the InitializeResult MCP event (mcp_server_name=Demo, mcp_client_name=Postman Client, appcategory='MCP Server').
- Ensure MCP events land in the icebergnaa app/alert tables for the tenant before querying Looker (AWS-only stack with naa_trino configured).

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to Looker | The query against the app_event view returns at least one row (regression guard: the widget previously lived on alert_event and would be empty here): mcp_server_name is present in the results every row has a non-NULL distinct_session_count >= 1 |
| 2 | Open the Explorer | This validates that the rebuilt widget reads MCP server usage from app_event (ENG-1047431), keyed on mcp_server_name with a distinct_session_count measure under the widget's InitializeResult / 'MCP Server' appcategory filters. |
| 3 | Select model Netskope, view app_event | — |
| 4 | Add fields: app_event.event_timestamp_date, app_event.mcp_server_name, app_event.distinct_session_count | — |
| 5 | Add filter: app_event.ns_tenant_id = <tenant_id> | — |
| 6 | Add filter: app_event.event_timestamp_date = naa_timeout window anchored to event send time | — |
| 7 | Add filter: app_event.user = naa_data_qe_mcp_% | — |
| 8 | Add filter: app_event.appcategory = 'MCP Server' | — |
| 9 | Add filter: app_event.mcp_activity = InitializeResult | — |
| 10 | Sort by app_event.mcp_server_name, app_event.distinct_session_count desc | — |
| 11 | Click Run | — |
| 12 | Inspect returned rows for mcp_server_name and distinct_session_count | — |

## Expected Results

- The query against the app_event view returns at least one row (regression guard: the widget previously lived on alert_event and would be empty here): mcp_server_name is present in the results every row has a non-NULL distinct_session_count >= 1
- This validates that the rebuilt widget reads MCP server usage from app_event (ENG-1047431), keyed on mcp_server_name with a distinct_session_count measure under the widget's InitializeResult / 'MCP Server' appcategory filters.

## Notes

Migrated from TestRail C49061018. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Application Events > MCP Events.
