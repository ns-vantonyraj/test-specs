---
schema_version: 1
id: TC-2478
title: 'Validate Filters on To-Do: Applications that may need to be managed Widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment QBR-dashboard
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
  - C2462904
  jira: []
---

## Objective

Validate Filters on To-Do: Applications that may need to be managed Widget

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
| 2 | Update the values on the filter: | Dimensions - Application, Application Instance ID, Application Instance Name , Activity |
| 3 | Application Events Event Date Required | Measures - Sum File Size (MB) |
| 4 | Ápplication Events Sanctioned (Yes / No) | — |
| 5 | Ápplication Events # Instances | — |
| 6 | Ápplication Events Category | — |
| 7 | Ápplication Events Activity | — |
| 8 | Ápplication Events Access Metho Custom Fields Managed/Unmanaged | — |

## Expected Results

- Widget data should show :
- Dimensions - Application, Application Instance ID, Application Instance Name , Activity
- Measures - Sum File Size (MB)

## Notes

Migrated from TestRail C2462904. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
