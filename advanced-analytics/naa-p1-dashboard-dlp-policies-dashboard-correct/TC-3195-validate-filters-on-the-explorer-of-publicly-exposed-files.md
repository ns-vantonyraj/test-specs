---
schema_version: 1
id: TC-3195
title: 'Validate Filters on the explorer of Publicly Exposed Files with DLP Violations

  widget'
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
  - C2464415
  jira: []
---

## Objective

Validate Filters on the explorer of Publicly Exposed Files with DLP Violations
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
| 2 | Update the values on the filter: | Dimensions - Alerts Object Name, Alerts Exposure, Alerts Policy Name, Alerts Application, Alerts DLP Rule, Alerts DLP Rule Severity, Alerts Action, Alerts Access Method |
| 3 | Alerts Event Date | Measures - Alerts # Alerts |
| 4 | Alerts Exposure | — |
| 5 | Alerts Alert Type | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Object Name, Alerts Exposure, Alerts Policy Name, Alerts Application, Alerts DLP Rule, Alerts DLP Rule Severity, Alerts Action, Alerts Access Method
- Measures - Alerts # Alerts

## Notes

Migrated from TestRail C2464415. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Policies Dashboard - correct.
