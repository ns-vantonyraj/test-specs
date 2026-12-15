---
schema_version: 1
id: TC-3256
title: Validate Data Discrepancy onTop Hostnames/Domains without SSL Inspection widget
product: Advanced Analytics
feature: NAA P1 Dashboard SSL Inspection Dashboard - correct
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2464476
  jira: []
---

## Objective

Validate Data Discrepancy onTop Hostnames/Domains without SSL Inspection widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | Dimensions - Transaction Events Request Hostname, Transaction Events Destination IP |
| 3 | Click on Explore Data from here option | Measures - Transaction Events Sum - Total Bytes(MB), Transaction Events #Events |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Transaction Events Request Hostname, Transaction Events Destination IP
- Measures - Transaction Events Sum - Total Bytes(MB), Transaction Events #Events

## Notes

Migrated from TestRail C2464476. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > SSL Inspection Dashboard - correct.
