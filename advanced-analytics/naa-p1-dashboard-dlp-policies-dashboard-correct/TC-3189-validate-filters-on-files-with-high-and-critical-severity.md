---
schema_version: 1
id: TC-3189
title: Validate filters on  Files with High and Critical Severity widget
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
  - C2464409
  jira: []
---

## Objective

Validate filters on  Files with High and Critical Severity widget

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
| 2 | Update the values on the filter: | Dimensions - Alert Object Name, Alerts Policy Name, Alerts DLP Rule, Alerts Applications, Alerts Destination Country, Alerts DLP Rule Count, Alerts Action |
| 3 | Alerts Event Date | — |
| 4 | Alerts Alert Type | — |
| 5 | Alerts DLP Rule Severity | — |
| 6 | Alerts Access Method | — |

## Expected Results

- Widget data should show :
- Dimensions - Alert Object Name, Alerts Policy Name, Alerts DLP Rule, Alerts Applications, Alerts Destination Country, Alerts DLP Rule Count, Alerts Action

## Notes

Migrated from TestRail C2464409. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Policies Dashboard - correct.
