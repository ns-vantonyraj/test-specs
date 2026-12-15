---
schema_version: 1
id: TC-2724
title: Validate Filters on Data Movement to Non-Corporate Instances (# of Events)  widget
product: Advanced Analytics
feature: NAA P2 Dashboard Data Security Posture Management Dashboard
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
  - C2463773
  jira: []
---

## Objective

Validate Filters on Data Movement to Non-Corporate Instances (# of Events)  widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | Widget data should show : |
| 2 | — | Measures - Application Events #Events |
| 3 | — | 2.Dimensions - Application Events Application , Application Events Application Instance ID , Application Events Activity |

## Expected Results

- Widget data should show :
- Measures - Application Events #Events
- 2.Dimensions - Application Events Application , Application Events Application Instance ID , Application Events Activity

## Notes

Migrated from TestRail C2463773. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Security Posture Management Dashboard.
