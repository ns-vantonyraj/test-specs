---
schema_version: 1
id: TC-3181
title: Validate Filters on Trend of Top Applications Triggering DLP Alerts widget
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
  - C2464401
  jira: []
---

## Objective

Validate Filters on Trend of Top Applications Triggering DLP Alerts widget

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
| 2 | Update the values on the filter: | Dimensions- Alerts DLP rule severity,  Alerts Application, Pivot Ranks pivot Rank |
| 3 | Alerts Event Date | Measures - Alerts # Alerts |
| 4 | Alerts Alert Type | — |
| 5 | Pivot Ranks Pivot Ranked Dimension | — |
| 6 | Pivot Ranks Pivot Ranked Measure | — |
| 7 | Alerts Application | — |
| 8 | Pivot Ranks Pivot Rank Limit | — |

## Expected Results

- Widget data should show :
- Dimensions- Alerts DLP rule severity,  Alerts Application, Pivot Ranks pivot Rank
- Measures - Alerts # Alerts

## Notes

Migrated from TestRail C2464401. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Policies Dashboard - correct.
