---
schema_version: 1
id: TC-2886
title: Validate Filters on Destination Countries with Critical &amp; High DLP Alerts  widget
product: Advanced Analytics
feature: NAA P2 Dashboard Data Governance & Privacy Dashboard Dashboard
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
  - C2463935
  jira: []
---

## Objective

Validate Filters on Destination Countries with Critical &amp; High DLP Alerts  widget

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
| 2 | — | Measures - Alerts |
| 3 | — | Dimensions - Alerts  Destination Country,Alerts DLP Rule Severity |

## Expected Results

- Widget data should show :
- Measures - Alerts
- Dimensions - Alerts  Destination Country,Alerts DLP Rule Severity

## Notes

Migrated from TestRail C2463935. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Governance & Privacy Dashboard Dashboard.
