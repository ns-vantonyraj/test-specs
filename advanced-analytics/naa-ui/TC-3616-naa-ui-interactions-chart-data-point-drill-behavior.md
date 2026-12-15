---
schema_version: 1
id: TC-3616
title: NAA UI interactions — chart data point drill behavior
product: Advanced Analytics
feature: NAA UI
component: naa-ui
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/dashboard_tests/naa_ui/test_naa_ui_interactions.py
    name: test_drill_modal_behavior
traceability:
  covers:
  - C51096785
  jira: []
---

## Objective

NAA UI interactions — chart data point drill behavior

## Preconditions

- The target dashboard renders a chart tile with data in the embed.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Open CISO Dashboard. | A drill modal opens, matching the pinned baseline from Looker 26.0.58. |
| 2 | Click a chart data point. | — |

## Expected Results

- A drill modal opens, matching the pinned baseline from Looker 26.0.58.

## Notes

Migrated from TestRail C51096785. Source section: NAA UI.
