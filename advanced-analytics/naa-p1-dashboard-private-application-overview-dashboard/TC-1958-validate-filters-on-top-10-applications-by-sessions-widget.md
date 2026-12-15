---
schema_version: 1
id: TC-1958
title: 'Validate Filters on Top 10 Applications by # Sessions Widget'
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
  - C2462218
  jira: []
---

## Objective

Validate Filters on Top 10 Applications by # Sessions Widget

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
| 2 | Update the values on the filter: | Dimensions - Destination Host |
| 3 | Network Events Event Date Required | Measures - Network Sessions |
| 4 | Network Events Publisher CN | Calculations - Application Destination, Sum - Total Network Sessions |
| 5 | Network Events Destination Host | — |
| 6 | Network Events User | — |
| 7 | Network Events Traffic Type | — |

## Expected Results

- Widget data should show :
- Dimensions - Destination Host
- Measures - Network Sessions
- Calculations - Application Destination, Sum - Total Network Sessions

## Notes

Migrated from TestRail C2462218. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
