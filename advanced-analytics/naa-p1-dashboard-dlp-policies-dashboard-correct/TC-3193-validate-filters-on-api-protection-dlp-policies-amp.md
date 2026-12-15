---
schema_version: 1
id: TC-3193
title: Validate Filters on API Protection DLP Policies &amp; Resulting Actions widget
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
  - C2464413
  jira: []
---

## Objective

Validate Filters on API Protection DLP Policies &amp; Resulting Actions widget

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
| 2 | Update the values on the filter: | Dimensions -Alerts Policy Name, Alerts DLP Rule, Alerts Actions |
| 3 | Alerts Event Date | Measures - Alerts # Alerts |
| 4 | Alerts Policy Name | — |
| 5 | Alerts Alert Type | — |
| 6 | Alerts Access Method | — |

## Expected Results

- Widget data should show :
- Dimensions -Alerts Policy Name, Alerts DLP Rule, Alerts Actions
- Measures - Alerts # Alerts

## Notes

Migrated from TestRail C2464413. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Policies Dashboard - correct.
