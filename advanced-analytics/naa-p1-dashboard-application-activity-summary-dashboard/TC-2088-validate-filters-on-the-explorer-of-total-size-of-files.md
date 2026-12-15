---
schema_version: 1
id: TC-2088
title: Validate filters on the explorer of Total Size of Files Uploaded/Downloaded widget
product: Advanced Analytics
feature: NAA P1 Dashboard Application Activity Summary_Dashboard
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
  - C2462395
  jira: []
---

## Objective

Validate filters on the explorer of Total Size of Files Uploaded/Downloaded widget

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
| 2 | Update the values on the filter: | Dimension - User, Organization Unit Level1 |
| 3 | Application Events Activity | Measures - Events, Objects, Sum-File Size, Total Size of Files Uploaded, Total Size of Files Downloaded |
| 4 | Application Events Events Date | — |
| 5 | Application Events Application | — |
| 6 | Application Events Sanctioned (Yes / No) | — |
| 7 | Application Events Organization Unit Level1 | — |

## Expected Results

- Widget data should show :
- Dimension - User, Organization Unit Level1
- Measures - Events, Objects, Sum-File Size, Total Size of Files Uploaded, Total Size of Files Downloaded

## Notes

Migrated from TestRail C2462395. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Application Activity Summary_Dashboard.
