---
schema_version: 1
id: TC-2362
title: 'Validate Filters Data Discrepancy on the explorer of Compliance Certification Breakdown

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment-Dashboard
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
  - C2462787
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of Compliance Certification Breakdown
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
| 2 | Update the values on the filter: | Dimensions: Page Events Complaince Certification |
| 3 | Page Events Event Date | Measures - Page Events #Appications, Page events Sum - Total Bytes |

## Expected Results

- Widget data should show :
- Dimensions: Page Events Complaince Certification
- Measures - Page Events #Appications, Page events Sum - Total Bytes

## Notes

Migrated from TestRail C2462787. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment-Dashboard.
