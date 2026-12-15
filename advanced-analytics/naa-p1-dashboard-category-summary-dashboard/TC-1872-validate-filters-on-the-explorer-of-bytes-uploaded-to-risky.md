---
schema_version: 1
id: TC-1872
title: 'Validate Filters on the explorer of Bytes Uploaded to Risky Applications

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Category Summary-dashboard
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
  - C2462121
  jira: []
---

## Objective

Validate Filters on the explorer of Bytes Uploaded to Risky Applications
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
| 2 | Update the values on the filter: | Dimensions -  Page Events Applications |
| 3 | Page Events Event Date | Measures - Page Events #Sum Bytes Uploaded,Page Events #Events |
| 4 | Page Events CCL | — |
| 5 | Page Events Traffic Type | — |
| 6 | Page Events Category | — |
| 7 | Page Events Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions -  Page Events Applications
- Measures - Page Events #Sum Bytes Uploaded,Page Events #Events

## Notes

Migrated from TestRail C2462121. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Category Summary-dashboard.
