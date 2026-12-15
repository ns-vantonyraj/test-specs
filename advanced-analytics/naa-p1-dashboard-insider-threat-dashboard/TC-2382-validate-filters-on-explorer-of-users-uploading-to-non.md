---
schema_version: 1
id: TC-2382
title: 'Validate Filters on explorer of # Users Uploading to Non-Corporate Instances Widget'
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
  - C2462808
  jira: []
---

## Objective

Validate Filters on explorer of # Users Uploading to Non-Corporate Instances Widget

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
| 2 | Update the values on the filter: | Measures -  Users |
| 3 | Ápplication Events Event Date | — |
| 4 | Required | — |
| 5 | Ápplication Events Activity | — |
| 6 | Ápplication Events Application Instance ID | — |
| 7 | Ápplication Events Access Method | — |

## Expected Results

- Widget data should show :
- Measures -  Users

## Notes

Migrated from TestRail C2462808. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Insider Threat Dashboard.
