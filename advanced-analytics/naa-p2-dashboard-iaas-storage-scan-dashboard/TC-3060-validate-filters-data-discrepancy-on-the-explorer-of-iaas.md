---
schema_version: 1
id: TC-3060
title: Validate Filters Data Discrepancy  on the explorer of IaaS - Public Buckets widget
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
  - C2464110
  jira: []
---

## Objective

Validate Filters Data Discrepancy  on the explorer of IaaS - Public Buckets widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts CSA Asset Tags, Alerts CSA Account Name, Alerts Object Name, Alerts Application, Alerts CSA Rule Name |
| 3 | Alerts Event Date | Measures - Alerts #Objects |
| 4 | Alerts Application | — |
| 5 | Alerts Access Method | — |
| 6 | Alerts CSA Rule Name | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts CSA Asset Tags, Alerts CSA Account Name, Alerts Object Name, Alerts Application, Alerts CSA Rule Name
- Measures - Alerts #Objects

## Notes

Migrated from TestRail C2464110. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS Storage Scan Dashboard.
