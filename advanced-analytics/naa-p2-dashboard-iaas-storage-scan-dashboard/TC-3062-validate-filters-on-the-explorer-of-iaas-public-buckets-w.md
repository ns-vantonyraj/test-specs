---
schema_version: 1
id: TC-3062
title: Validate Filters on the explorer of IaaS - Public Buckets w/ DLP widget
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
  - C2464112
  jira: []
---

## Objective

Validate Filters on the explorer of IaaS - Public Buckets w/ DLP widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts Object Name, Alerts CSA Rule Name, Alerts DLP Profile, Alerts DLP Rule, Alerts Application Instance ID, Alerts File Path, Alerts CSA Region Name |
| 3 | Alerts Event Date | Calculations- Bucket, CSA Rule |
| 4 | Alerts Alert Type | — |
| 5 | Alerts Access Method | — |
| 6 | Alerts Application | — |
| 7 | Alerts CSA Rule Name | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Object Name, Alerts CSA Rule Name, Alerts DLP Profile, Alerts DLP Rule, Alerts Application Instance ID, Alerts File Path, Alerts CSA Region Name
- Calculations- Bucket, CSA Rule

## Notes

Migrated from TestRail C2464112. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS Storage Scan Dashboard.
