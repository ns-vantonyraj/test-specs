---
schema_version: 1
id: TC-2980
title: Validate Filters on Top 20 Risky Applications with Low GDPR Level widget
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
  - C2464029
  jira: []
---

## Objective

Validate Filters on Top 20 Risky Applications with Low GDPR Level widget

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
| 2 | Update the values on the filter: | Dimensions - Page Events Application, Page Events Category, Page Events CCL |
| 3 | Page Events GDPR Level | Measures - Page Events Sessions, Page Events Users, Page Events Sum - Bytes Uploaded, Page Events Sum - Bytes Downloaded, Page Events Sum - Total Bytes |
| 4 | Page Events Event Date | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Application, Page Events Category, Page Events CCL
- Measures - Page Events Sessions, Page Events Users, Page Events Sum - Bytes Uploaded, Page Events Sum - Bytes Downloaded, Page Events Sum - Total Bytes

## Notes

Migrated from TestRail C2464029. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > GDPR Dashboard.
