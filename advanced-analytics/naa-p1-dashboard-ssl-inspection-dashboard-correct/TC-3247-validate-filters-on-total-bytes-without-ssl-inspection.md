---
schema_version: 1
id: TC-3247
title: Validate Filters on Total Bytes without SSL Inspection widget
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
  - C2464467
  jira: []
---

## Objective

Validate Filters on Total Bytes without SSL Inspection widget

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
| 2 | Update the values on the filter: | Measures - Total Bytes Without SSL Inspection |
| 3 | Transaction Events Event Date | — |
| 4 | Transaction Events Request Hostname | — |

## Expected Results

- Widget data should show :
- Measures - Total Bytes Without SSL Inspection

## Notes

Migrated from TestRail C2464467. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > SSL Inspection Dashboard - correct.
