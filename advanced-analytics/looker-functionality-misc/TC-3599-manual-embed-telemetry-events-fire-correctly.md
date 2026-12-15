---
schema_version: 1
id: TC-3599
title: 'Manual: embed telemetry events fire correctly'
product: Advanced Analytics
feature: Looker functionality MISC
component: looker-misc
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: not-automatable
not_automatable_reason: TestRail marks this case not automatable (custom_automatable=0); the original
  reason was not recorded.
automation:
  test_refs: []
traceability:
  covers:
  - C50965686
  jira: []
---

## Objective

Manual: embed telemetry events fire correctly

## Preconditions

- An embedded dashboard session with browser devtools open.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Load and run the embedded dashboard. | The listed telemetry events fire with correct payloads. Manual — browser devtools on a live session. Note: lazy tab runs may delay dashboard:run:complete. |
| 2 | Watch the telemetry events: dashboard:run:start\|complete, dashboard:tile:start\|complete, page:changed, dashboard:save:complete / look:save:complete, dashboard.dashboard_filters['Event Date']. | — |

## Expected Results

- The listed telemetry events fire with correct payloads. Manual — browser devtools on a live session. Note: lazy tab runs may delay dashboard:run:complete.

## Notes

Migrated from TestRail C50965686. Source section: Looker functionality > MISC.
