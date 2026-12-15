---
schema_version: 1
id: TC-3207
title: Validate Filters on the explorer of User Stitching widget
product: Advanced Analytics
feature: NAA P1 Dashboard User Investigation Dashboard - correct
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
  - C2464427
  jira: []
---

## Objective

Validate Filters on the explorer of User Stitching widget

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
| 2 | Update the values on the filter: | Dimensions  - Events User, Application Events from User, Application Events Application, Application Events Application Instance ID, Application Events Activity, Application Events Action |
| 3 | Application Events Event Date | 2.Measures -  Count of USB device ID |
| 4 | Application Events Activity | — |
| 5 | Application Events Application | — |
| 6 | Application Events Access Method | — |
| 7 | Application Events User | — |

## Expected Results

- Widget data should show :
- Dimensions  - Events User, Application Events from User, Application Events Application, Application Events Application Instance ID, Application Events Activity, Application Events Action
- 2.Measures -  Count of USB device ID

## Notes

Migrated from TestRail C2464427. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > User Investigation Dashboard - correct.
