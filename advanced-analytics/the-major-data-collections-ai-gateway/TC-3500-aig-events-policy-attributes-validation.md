---
schema_version: 1
id: TC-3500
title: AIG Events - Policy Attributes Validation
product: Advanced Analytics
feature: The Major Data Collections AI Gateway
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_aig_tests.py
    name: TestAigEventsEndToEnd::test_aig_events_policy_attributes
traceability:
  covers:
  - C48664441
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.029
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

AIG Events - Policy Attributes Validation

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Generate AIG v2 transaction event with x_aig_policy_evaluation array containing policy attributes (action, name, object_id, profiles, type) | All policy attributes match between ingested event x_aig_policy_evaluation array and Looker query results: |
| 2 | Send event via EventForwarder gRPC OTLP to target environment | - action |
| 3 | Wait for event to appear in Trino/Iceberg tables | - name |
| 4 | Query Looker API using aig_event_x_aig_policy_evaluation view with transaction_id and gateway_id filters | - object_id |
| 5 | Extract policy evaluation attributes from nested array results | - profiles |
| 6 | Compare actual Looker results with expected event data for each policy | - type |
| 7 | — | Note: Multiple rows expected if multiple policies evaluated |

## Expected Results

- All policy attributes match between ingested event x_aig_policy_evaluation array and Looker query results:
- - action
- - name
- - object_id
- - profiles
- - type
- Note: Multiple rows expected if multiple policies evaluated

## Notes

Migrated from TestRail C48664441. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > AI Gateway.
