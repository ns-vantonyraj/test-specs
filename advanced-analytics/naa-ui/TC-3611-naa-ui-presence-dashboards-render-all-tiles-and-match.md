---
schema_version: 1
id: TC-3611
title: NAA UI presence — dashboards render all tiles and match baselines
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
  - path: data_qe/tests/raven_tests/dashboard_tests/naa_ui/test_naa_ui_presence.py
    name: test_naa_ui_dashboard_presence
traceability:
  covers:
  - C51096780
  jira: []
---

## Objective

NAA UI presence — dashboards render all tiles and match baselines

## Preconditions

- QA01 environment reachable; the configured dashboards exist in the Netskope Library; a recorded tile-title baseline per dashboard.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Open each configured dashboard in the NAA WebUI embed. | Every configured dashboard renders all its tiles; tile titles match the recorded baselines. A missing, blank or erroring tile fails the check; a whole layer failing to render is reported separately so the cache issue is distinguishable from a broken dashboard. |
| 2 | Clear the dashboard cache and refresh. | — |
| 3 | Wait for every tile to render. | — |
| 4 | Compare every tile title against the recorded baseline. | — |

## Expected Results

- Every configured dashboard renders all its tiles; tile titles match the recorded baselines. A missing, blank or erroring tile fails the check; a whole layer failing to render is reported separately so the cache issue is distinguishable from a broken dashboard.

## Notes

Migrated from TestRail C51096780. Source section: NAA UI.
