---
schema_version: 1
id: TC-1984
title: 'Validate Filters Data Discrepancy  on the explorer of Top 15 Categories by # of Malware Alerts

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Security Leader-Dashboard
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
  - C2462244
  jira: []
---

## Objective

Validate Filters Data Discrepancy  on the explorer of Top 15 Categories by # of Malware Alerts
widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts Malware Type, Malware, Trojan, Virus, Null |
| 3 | Alerts Alert Type | Measures - Alerts |
| 4 | Alerts Event Date | — |
| 5 | Alerts Malware Type | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Malware Type, Malware, Trojan, Virus, Null
- Measures - Alerts

## Notes

Migrated from TestRail C2462244. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Leader-Dashboard.
