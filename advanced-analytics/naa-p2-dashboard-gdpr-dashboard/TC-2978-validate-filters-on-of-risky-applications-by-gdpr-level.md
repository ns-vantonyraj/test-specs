---
schema_version: 1
id: TC-2978
title: 'Validate Filters on  # of Risky Applications by GDPR Level widget'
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
  - C2464027
  jira: []
---

## Objective

Validate Filters on  # of Risky Applications by GDPR Level widget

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
| 2 | Update the values on the filter: | Dimensions - Page Events GDPR Level |
| 3 | Page Events Event Date | Measures - Page Events Applications |

## Expected Results

- Widget data should show :
- Dimensions - Page Events GDPR Level
- Measures - Page Events Applications

## Notes

Migrated from TestRail C2464027. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > GDPR Dashboard.
