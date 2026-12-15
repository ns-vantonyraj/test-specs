---
schema_version: 1
id: TC-3493
title: test_mcp_app_all_dimensions
product: Advanced Analytics
feature: Application Events MCP Events
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_mcp_event_tests.py
    name: TestMcpEventEndToEnd::test_mcp_app_all_dimensions
traceability:
  covers:
  - C48626159
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.019
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

test_mcp_app_all_dimensions

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | All 21 MCP dimension fields are present as keys in every returned row (none/missing/absent), and at least one row is returned. |

## Expected Results

- All 21 MCP dimension fields are present as keys in every returned row (none/missing/absent), and at least one row is returned.

## Notes

Migrated from TestRail C48626159. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Application Events > MCP Events.
