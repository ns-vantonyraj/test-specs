---
schema_version: 1
id: TC-3613
title: NAA UI interactions — Schedule dialog opens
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
    name: test_schedule_dialog_renders
traceability:
  covers:
  - C51096782
  jira: []
---

## Objective

NAA UI interactions — Schedule dialog opens

## Preconditions

- The target dashboard renders in the embed.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Open DLP Incidents Status Monitoring. | The Schedule dialog opens and renders its core fields. |
| 2 | Open the dashboard actions menu. | — |
| 3 | Click Schedule. | — |

## Expected Results

- The Schedule dialog opens and renders its core fields.

## Notes

Migrated from TestRail C51096782. Source section: NAA UI.
