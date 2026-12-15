---
schema_version: 1
id: TC-3058
title: Validate Filters on the explorer of Public Buckets widget
product: Advanced Analytics
feature: NAA P2 Dashboard IaaS Storage Scan Dashboard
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
  - C2464108
  jira: []
---

## Objective

Validate Filters on the explorer of Public Buckets widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to Explorer | Widget data should show : |
| 2 | Update the values on the filter: | Measures - Alerts #Objects |
| 3 | Alerts Event Date | — |
| 4 | Alerts Application | — |
| 5 | Alerts CSA Rule Name | — |
| 6 | Alerts Access Method | — |

## Expected Results

- Widget data should show :
- Measures - Alerts #Objects

## Notes

Migrated from TestRail C2464108. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS Storage Scan Dashboard.
