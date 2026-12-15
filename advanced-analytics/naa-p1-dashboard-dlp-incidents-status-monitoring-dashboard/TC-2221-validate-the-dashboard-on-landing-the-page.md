---
schema_version: 1
id: TC-2221
title: Validate the dashboard on landing the page
product: Advanced Analytics
feature: NAA P1 Dashboard DLP Incidents Status Monitoring  Dashboard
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
  - C2462644
  jira: []
---

## Objective

Validate the dashboard on landing the page

## Preconditions

- Login to tenant gui
- Netskope Library >Web Usage Summary
- Widgets should be loaded with data

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify whether the widgets on the dashboard load correctly | Dashboard should load without any errors |
| 2 | Verify that the number of Widgets displayed on the dashboard | Total 18 Widgets should be populated with data |

## Expected Results

- Dashboard should load without any errors
- Total 18 Widgets should be populated with data

## Notes

Migrated from TestRail C2462644. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Incidents Status Monitoring  Dashboard.
