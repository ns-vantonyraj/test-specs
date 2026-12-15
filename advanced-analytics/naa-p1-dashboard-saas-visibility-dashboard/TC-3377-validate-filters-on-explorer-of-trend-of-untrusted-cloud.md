---
schema_version: 1
id: TC-3377
title: 'Validate Filters on explorer of Trend of Untrusted Cloud Applications &amp; Total Bytes

  widget'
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
  - C2464773
  jira: []
---

## Objective

Validate Filters on explorer of Trend of Untrusted Cloud Applications &amp; Total Bytes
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
| 2 | Update the values on the filter: | Dimensions - Page Events Event Week |
| 3 | Page Events Event Date | Measures - Apps With Poor Trust Score, Page Events Sum - Total Bytes, Bytes Counts From Poor Trust Score Apps |
| 4 | Page Events Sanctioned (Yes / No) | — |
| 5 | Page Events User | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Event Week
- Measures - Apps With Poor Trust Score, Page Events Sum - Total Bytes, Bytes Counts From Poor Trust Score Apps

## Notes

Migrated from TestRail C2464773. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > SaaS Visibility Dashboard.
