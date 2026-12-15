---
schema_version: 1
id: TC-2355
title: 'Validate Data Discrepancy on Organization Unit &amp; Application Instance by Total Size of Files

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment-Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2462780
  jira: []
---

## Objective

Validate Data Discrepancy on Organization Unit &amp; Application Instance by Total Size of Files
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
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | Dimensions: Application Events Organization Unit Level1, Application Events Application, Application Events Application Instacne ID |
| 3 | Click on Explore Data from here option | Measures - Applications Events #Objects, Application Events Sum - Fize Size |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions: Application Events Organization Unit Level1, Application Events Application, Application Events Application Instacne ID
- Measures - Applications Events #Objects, Application Events Sum - Fize Size

## Notes

Migrated from TestRail C2462780. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment-Dashboard.
