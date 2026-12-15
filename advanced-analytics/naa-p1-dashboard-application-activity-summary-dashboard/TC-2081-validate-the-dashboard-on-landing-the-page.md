---
schema_version: 1
id: TC-2081
title: Validate the dashboard on landing the page
product: Advanced Analytics
feature: NAA P1 Dashboard Application Activity Summary_Dashboard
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
  - C2462388
  jira: []
---

## Objective

Validate the dashboard on landing the page

## Preconditions

- Login to tenant gui
- Go to Advanced Analytics > Netskope Library > Application Activity Summary
- Widgets should be loaded with data

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify whether the widgets on the dashboard load correctly | Dashboard should load without any errors |
| 2 | Verify that the number of Widgets displayed on the dashboard | Total 7 Widgets should be populated with data |

## Expected Results

- Dashboard should load without any errors
- Total 7 Widgets should be populated with data

## Notes

Migrated from TestRail C2462388. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Application Activity Summary_Dashboard.
