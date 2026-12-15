---
schema_version: 1
id: TC-3199
title: Validate Filters on the explorer of Detail for a Given Policy widget
product: Advanced Analytics
feature: NAA P1 Dashboard DLP Policies Dashboard - correct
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
  - C2464419
  jira: []
---

## Objective

Validate Filters on the explorer of Detail for a Given Policy widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts Policy Name, Alerts DLP Rule, Alerts Application, Alerts Application Instance Id,  Alerts DLP Rule Severity, Alerts Activity , Alerts Action |
| 3 | Alerts Alert Type | Measures - Alerts #Alerts |
| 4 | Alerts Event Date | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Policy Name, Alerts DLP Rule, Alerts Application, Alerts Application Instance Id,  Alerts DLP Rule Severity, Alerts Activity , Alerts Action
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2464419. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Policies Dashboard - correct.
