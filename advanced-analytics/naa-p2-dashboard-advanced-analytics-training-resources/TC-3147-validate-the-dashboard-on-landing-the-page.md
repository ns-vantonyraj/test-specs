---
schema_version: 1
id: TC-3147
title: Validate the dashboard on landing the page
product: Advanced Analytics
feature: NAA P2 Dashboard Advanced Analytics Training Resources
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2464197
  jira: []
---

## Objective

Validate the dashboard on landing the page

## Preconditions

- Login to tenant gui
- Netskope Library > Insights > Advanced Analytics Training Resources
- Widgets should be loaded with data

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify whether the widgets on the dashboard load correctly | Dashboard should load without any errors |
| 2 | Verify that the number of Widgets displayed on the dashboard | — |

## Expected Results

- Dashboard should load without any errors

## Notes

Migrated from TestRail C2464197. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Advanced Analytics Training Resources.
