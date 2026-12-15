---
schema_version: 1
id: TC-2641
title: Validate the dashboard on landing the page
product: Advanced Analytics
feature: NAA P2 Dashboard CISO Dashboard with Top OUs Dashboard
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
  - C2463690
  jira: []
---

## Objective

Validate the dashboard on landing the page

## Preconditions

- Login to tenant gui
- Netskope Library > Insights > CISO Dashboard with Top OUs
- Widgets should be loaded with data

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify whether the widgets on the dashboard load correctly | Dashboard should load without any errors |
| 2 | Verify that the number of Widgets displayed on the dashboard | Total 27 Widgets should be populated with data |

## Expected Results

- Dashboard should load without any errors
- Total 27 Widgets should be populated with data

## Notes

Migrated from TestRail C2463690. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard with Top OUs Dashboard.
