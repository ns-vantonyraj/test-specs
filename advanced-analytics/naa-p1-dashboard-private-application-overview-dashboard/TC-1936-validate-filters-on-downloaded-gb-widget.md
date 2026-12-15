---
schema_version: 1
id: TC-1936
title: Validate Filters on Downloaded (GB) Widget
product: Advanced Analytics
feature: NAA P1 Dashboard Private Application Overview-dashboard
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
  - C2462196
  jira: []
---

## Objective

Validate Filters on Downloaded (GB) Widget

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
| 2 | Update the values on the filter: | Dimensions-  Bytes Downloaded, Downloaded |
| 3 | Network Events Event Date Required | Measures - Total Bytes Uploaded |
| 4 | Network Events Publisher CN | — |
| 5 | Network Events Destination Host | — |
| 6 | Network Events User | — |
| 7 | Network Events Traffic Type | — |

## Expected Results

- Widget data should show :
- Dimensions-  Bytes Downloaded, Downloaded
- Measures - Total Bytes Uploaded

## Notes

Migrated from TestRail C2462196. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
