---
schema_version: 1
id: TC-2386
title: Validate Filters on Trend of Uploads to Non-Corporate Instances Widget
product: Advanced Analytics
feature: NAA P1 Dashboard Insider Threat Dashboard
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
  - C2462812
  jira: []
---

## Objective

Validate Filters on Trend of Uploads to Non-Corporate Instances Widget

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
| 2 | Update the values on the filter: | Dimensions - Events Date |
| 3 | Álerts Event Date | Measures - Events |
| 4 | Required | — |
| 5 | Ápplication Events Event Date | — |
| 6 | Required | — |
| 7 | Ápplication Events Activity | — |
| 8 | Ápplication Events Application Instance ID | — |
| 9 | Ápplication Events Access Method | — |

## Expected Results

- Widget data should show :
- Dimensions - Events Date
- Measures - Events

## Notes

Migrated from TestRail C2462812. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Insider Threat Dashboard.
