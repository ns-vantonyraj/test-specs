---
schema_version: 1
id: TC-2988
title: 'Validate Filters on the explorer of # of Applications Allowing Data Download widget'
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
  - C2464037
  jira: []
---

## Objective

Validate Filters on the explorer of # of Applications Allowing Data Download widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to Explorer | "Widget data should show : |
| 2 | Update the values on the filter: | Dimensions - Page Events Allow Downloaded Data |
| 3 | Page Events Event Date | Measures - Page Events #Applications" |

## Expected Results

- "Widget data should show :
- Dimensions - Page Events Allow Downloaded Data
- Measures - Page Events #Applications"

## Notes

Migrated from TestRail C2464037. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > GDPR Dashboard.
