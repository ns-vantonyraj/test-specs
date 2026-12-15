---
schema_version: 1
id: TC-3618
title: NAA UI interactions — custom viz renders after tab switch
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
    name: test_custom_viz_tab_switch
traceability:
  covers:
  - C51096787
  jira: []
---

## Objective

NAA UI interactions — custom viz renders after tab switch

## Preconditions

- The configured custom-viz dashboards (radialgauge / liquid fill / sankey) render in the embed.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Open each configured custom-viz dashboard. | The custom-viz tiles still render after the tab switch — no empty-on-first-access regression (ENG-661339 shape). |
| 2 | Switch the browser tab away and back. | — |
| 3 | Check the custom-viz tiles still render. | — |

## Expected Results

- The custom-viz tiles still render after the tab switch — no empty-on-first-access regression (ENG-661339 shape).

## Notes

Migrated from TestRail C51096787. Source section: NAA UI.
