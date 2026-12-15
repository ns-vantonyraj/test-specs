---
schema_version: 1
id: TC-2782
title: 'Validate Filters on TO DO: Apps that may need to be managed widget'
product: Advanced Analytics
feature: 'NAA P2 Dashboard Risk Management: Cloud Services Dashboard'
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
  - C2463831
  jira: []
---

## Objective

Validate Filters on TO DO: Apps that may need to be managed widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | Widget data should show : |
| 2 | — | Measures -  Application Events Sum - File Size(GB) |
| 3 | — | 2.Dimensions - Application Events Activity ,Application Events Application,Application Events Application Instance ID |

## Expected Results

- Widget data should show :
- Measures -  Application Events Sum - File Size(GB)
- 2.Dimensions - Application Events Activity ,Application Events Application,Application Events Application Instance ID

## Notes

Migrated from TestRail C2463831. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
