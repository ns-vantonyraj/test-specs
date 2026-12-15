---
schema_version: 1
id: TC-3612
title: NAA UI interactions — download dashboard data as CSV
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
    name: test_download_csv
traceability:
  covers:
  - C51096781
  jira: []
---

## Objective

NAA UI interactions — download dashboard data as CSV

## Preconditions

- The target dashboard renders at least one data tile in the embed.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Open DLP Incidents Status Monitoring. | A non-empty data file downloads through the embed. |
| 2 | Hover a tile and open its Widget actions menu. | — |
| 3 | Click Download data. | — |
| 4 | Wait for the browser download to finish and save the file. | — |

## Expected Results

- A non-empty data file downloads through the embed.

## Notes

Migrated from TestRail C51096781. Source section: NAA UI.
