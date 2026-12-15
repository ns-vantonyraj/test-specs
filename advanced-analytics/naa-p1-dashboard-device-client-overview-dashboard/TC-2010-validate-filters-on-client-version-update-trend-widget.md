---
schema_version: 1
id: TC-2010
title: Validate Filters on Client Version Update Trend Widget
product: Advanced Analytics
feature: NAA P1 Dashboard Device Client Overview-Dashboard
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
  - C2462270
  jira: []
---

## Objective

Validate Filters on Client Version Update Trend Widget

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
| 2 | Update the values on the filter: | Dimensions-  Client Version (Major Release) General, Client Version Update Date - Historical Data |
| 3 | Devices Event Date Required | Measures - Hostnames |
| 4 | Devices Hostname | — |
| 5 | Devices User | — |
| 6 | Devices OS | — |
| 7 | Devices Current Client Status Update Reason | — |

## Expected Results

- Widget data should show :
- Dimensions-  Client Version (Major Release) General, Client Version Update Date - Historical Data
- Measures - Hostnames

## Notes

Migrated from TestRail C2462270. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Device Client Overview-Dashboard.
