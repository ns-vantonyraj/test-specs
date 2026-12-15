---
schema_version: 1
id: TC-1956
title: Validate Filters on Application Ports Discovered widget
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
  - C2462216
  jira: []
---

## Objective

Validate Filters on Application Ports Discovered widget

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
| 2 | Update the values on the filter: | Dimensions - Policy Name, Destination Host, IP Protocol, Port Number |
| 3 | Network Events Event Date Required | Measures - Sum of Total Bytes |
| 4 | Network Events Publisher CN | Calculations - Total Traffic (GB) |
| 5 | Network Events Destination Host | — |
| 6 | Network Events User | — |
| 7 | Network Events Traffic Type | — |

## Expected Results

- Widget data should show :
- Dimensions - Policy Name, Destination Host, IP Protocol, Port Number
- Measures - Sum of Total Bytes
- Calculations - Total Traffic (GB)

## Notes

Migrated from TestRail C2462216. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
