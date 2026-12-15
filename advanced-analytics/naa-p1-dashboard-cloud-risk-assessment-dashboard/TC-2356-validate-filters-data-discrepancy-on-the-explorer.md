---
schema_version: 1
id: TC-2356
title: 'Validate Filters Data Discrepancy on the explorer of Organization Unit &amp; Application Instance
  by Total Size of Files

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment-Dashboard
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
  - C2462781
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of Organization Unit &amp; Application Instance by Total Size of Files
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
| 2 | Update the values on the filter: | Dimensions: Application Events Organization Unit Level1, Application Events Application, Application Events Application Instacne ID |
| 3 | Ápplication Events Application Instance ID | Measures - Applications Events #Objects, Application Events Sum - Fize Size |
| 4 | Ápplication Events Organization Unit Level1 | — |
| 5 | Ápplication Events Action | — |
| 6 | Ápplication Events Event Date | — |
| 7 | Ápplication Events Application | — |
| 8 | Ápplication Events Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions: Application Events Organization Unit Level1, Application Events Application, Application Events Application Instacne ID
- Measures - Applications Events #Objects, Application Events Sum - Fize Size

## Notes

Migrated from TestRail C2462781. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment-Dashboard.
