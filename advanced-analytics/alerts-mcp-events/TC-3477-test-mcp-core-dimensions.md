---
schema_version: 1
id: TC-3477
title: Test MCP Core dimensions
product: Advanced Analytics
feature: Alerts MCP Events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_mcp_event_tests.py
    name: TestMcpEventEndToEnd::test_mcp_alert_core
traceability:
  covers:
  - C48626143
  jira: []
---

## Objective

Test MCP Core dimensions

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

_No steps recorded in TestRail._

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C48626143. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts > MCP Events.
