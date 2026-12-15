---
schema_version: 1
id: TC-2974
title: 'Validate Filters on Applications Hosted outside of EU

  widget'
product: Advanced Analytics
feature: NAA P2 Dashboard GDPR Dashboard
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
  - C2464023
  jira: []
---

## Objective

Validate Filters on Applications Hosted outside of EU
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
| 2 | Update the values on the filter: | Measures - Page Events Applications |
| 3 | Page Events Destination Country | — |
| 4 | Page Events Event Date | — |

## Expected Results

- Widget data should show :
- Measures - Page Events Applications

## Notes

Migrated from TestRail C2464023. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > GDPR Dashboard.
