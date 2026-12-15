---
schema_version: 1
id: TC-3631
title: 'Alert schema: timestamp columns'
product: Advanced Analytics
feature: Schema Evolution ENG-1416342 alert table 55 fields (schema evolution)
component: schema-evolution
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C51300126
  jira: []
---

## Objective

Alert schema: timestamp columns

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest event with the scenario's ingest_overrides. | TC-INT-03 — initial_action_time / follow_up_action_scheduled_time / follow_up_action_taken_time land as timestamps rendered from the injected epoch seconds (prod-confirmed raw shape, test plan finding F4); asserted via to_unixtime() exact compare — NULL (the unconverted fallback failure mode) or millis reinterpretation both fail visibly. |

## Expected Results

- TC-INT-03 — initial_action_time / follow_up_action_scheduled_time / follow_up_action_taken_time land as timestamps rendered from the injected epoch seconds (prod-confirmed raw shape, test plan finding F4); asserted via to_unixtime() exact compare — NULL (the unconverted fallback failure mode) or millis reinterpretation both fail visibly.

## Notes

Migrated from TestRail C51300126. Source section: Schema Evolution > ENG-1416342 alert table 55 fields (schema evolution).
