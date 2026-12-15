---
schema_version: 1
id: TC-3564
title: action='allow' DLP alert is excluded from all 4 ranking widgets
product: Advanced Analytics
feature: NAA P1 Dashboard Data Security Insights Map
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C49313922
  jira: []
---

## Objective

action='allow' DLP alert is excluded from all 4 ranking widgets

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send one DLP alert with action='allow' (allow_action_excluded scenario) | 1. The allow-action alert is absent from all 4 ranking widgets |
| 2 | Run each of the Destination/Source/Apps/Profiles widget queries scoped to the scenario user_prefix, reproducing the tile's derived_action filter via alert_event.action <> 'allow' | 2. Without the alert_event.action filter the allow marker is returned and the test fails deterministically |
| 3 | Assert the allow-action alert is absent from each ranking widget | — |

## Expected Results

- 1. The allow-action alert is absent from all 4 ranking widgets
- 2. Without the alert_event.action filter the allow marker is returned and the test fails deterministically

## Notes

Migrated from TestRail C49313922. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Security Insights Map.
