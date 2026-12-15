---
schema_version: 1
id: TC-3257
title: Validate Filters on Top Hostnames/Domains without SSL Inspection widget
product: Advanced Analytics
feature: NAA P1 Dashboard SSL Inspection Dashboard - correct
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
  - C2464477
  jira: []
---

## Objective

Validate Filters on Top Hostnames/Domains without SSL Inspection widget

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
| 2 | Update the values on the filter: | Dimensions - Transaction Events Request Hostname, Transaction Events Destination IP |
| 3 | Transaction Events Event Date | Measures - Transaction Events Sum - Total Bytes(MB), Transaction Events #Events |
| 4 | Transaction Events Application Session ID | — |
| 5 | Transaction Events Request Hostname | — |

## Expected Results

- Widget data should show :
- Dimensions - Transaction Events Request Hostname, Transaction Events Destination IP
- Measures - Transaction Events Sum - Total Bytes(MB), Transaction Events #Events

## Notes

Migrated from TestRail C2464477. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > SSL Inspection Dashboard - correct.
