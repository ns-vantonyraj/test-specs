---
schema_version: 1
id: TC-3048
title: 'Validate Filters on the explorer of IaaS DLP by DLP Profiles, Applications, Instance IDs, Buckets,
  and # Objects widget'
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
  - C2464098
  jira: []
---

## Objective

Validate Filters on the explorer of IaaS DLP by DLP Profiles, Applications, Instance IDs, Buckets, and # Objects widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts DLP Profile, Alerts Application, Alerts Application Instance ID, Alerts File Path |
| 3 | Alerts Event Date | Measures - Alerts #Objects |
| 4 | Alerts Application | Calculations- Bucket |
| 5 | Alerts Alert Type | — |
| 6 | Alerts Access Method | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts DLP Profile, Alerts Application, Alerts Application Instance ID, Alerts File Path
- Measures - Alerts #Objects
- Calculations- Bucket

## Notes

Migrated from TestRail C2464098. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS Storage Scan Dashboard.
