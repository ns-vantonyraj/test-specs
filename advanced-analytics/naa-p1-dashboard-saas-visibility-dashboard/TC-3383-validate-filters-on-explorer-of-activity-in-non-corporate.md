---
schema_version: 1
id: TC-3383
title: Validate Filters on explorer of Activity in Non-Corporate Instances widget
product: Advanced Analytics
feature: NAA P1 Dashboard SaaS Visibility Dashboard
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
  - C2464779
  jira: []
---

## Objective

Validate Filters on explorer of Activity in Non-Corporate Instances widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to Explorer | "Widget data should show : |
| 2 | Update the values on the filter: | Dimensions - Ápplication Events Application, Ápplication Events Application Instance ID |
| 3 | Ápplication Events Application Instance ID | Measures - Ápplication Events #Events |
| 4 | Ápplication Events Event Date | — |
| 5 | Ápplication Events Sanctioned (Yes / No) | — |
| 6 | Ápplication Events User | — |

## Expected Results

- "Widget data should show :
- Dimensions - Ápplication Events Application, Ápplication Events Application Instance ID
- Measures - Ápplication Events #Events

## Notes

Migrated from TestRail C2464779. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > SaaS Visibility Dashboard.
