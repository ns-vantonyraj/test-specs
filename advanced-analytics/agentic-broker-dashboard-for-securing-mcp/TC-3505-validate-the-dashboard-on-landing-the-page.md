---
schema_version: 1
id: TC-3505
title: Validate the dashboard on landing the page
product: Advanced Analytics
feature: Agentic Broker Dashboard for Securing MCP
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C48683205
  jira: []
---

## Objective

Validate the dashboard on landing the page

## Preconditions

- Login to tenant gui
- Netskope Library > Agentic Broker Dashboard for Securing MCP
- Widgets should be loaded with data

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify whether the widgets on the dashboard load correctly | Dashboard should load without any errors |
| 2 | Verify that the number of Widgets displayed on the dashboard | Total 21 Widgets should be populated with data |

## Expected Results

- Dashboard should load without any errors
- Total 21 Widgets should be populated with data

## Notes

Migrated from TestRail C48683205. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Agentic Broker Dashboard for Securing MCP.
