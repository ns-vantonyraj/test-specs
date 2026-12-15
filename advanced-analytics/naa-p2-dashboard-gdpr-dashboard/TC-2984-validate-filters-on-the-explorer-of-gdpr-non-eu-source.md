---
schema_version: 1
id: TC-2984
title: Validate Filters on the explorer of GDPR - Non EU Source Countries to EU Destination Countries
  widget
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
  - C2464033
  jira: []
---

## Objective

Validate Filters on the explorer of GDPR - Non EU Source Countries to EU Destination Countries widget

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
| 2 | Update the values on the filter: | Dimensions - Page Events Source Category, Page Events Application, Page Events Destination Country |
| 3 | Page Events Destination Country | Measures - Page Events Sum - Bytes Uploaded |
| 4 | Page Events Event Date | — |
| 5 | Page Events Source Country | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Source Category, Page Events Application, Page Events Destination Country
- Measures - Page Events Sum - Bytes Uploaded

## Notes

Migrated from TestRail C2464033. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > GDPR Dashboard.
