---
schema_version: 1
id: TC-3491
title: test_mcp_app_user_general
product: Advanced Analytics
feature: Application Events MCP Events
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
    name: TestMcpEventEndToEnd::test_mcp_app_user_general
traceability:
  covers:
  - C48626157
  jira: []
---

## Objective

test_mcp_app_user_general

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

Migrated from TestRail C48626157. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Application Events > MCP Events.
