---
schema_version: 1
id: TC-3502
title: AIG Events - Policy General Dimensions Validation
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
    name: TestAigEventsEndToEnd::test_aig_events_policy_general_dimensions
traceability:
  covers:
  - C48664443
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.027
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

AIG Events - Policy General Dimensions Validation

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Generate AIG v2 transaction event with policy general attributes (x_cs_activity, x_cs_aig_attr, x_aig_action, x_aig_action_reason) | All policy general attributes match between ingested event and Looker query results: |
| 2 | Send event via EventForwarder gRPC OTLP to target environment | - x_cs_activity |
| 3 | Wait for event to appear in Trino/Iceberg tables | - x_cs_aig_attr |
| 4 | Query Looker API for the event using transaction_id and gateway_id filters | - x_aig_action |
| 5 | Extract policy general dimension fields from query results | - x_aig_action_reason |
| 6 | Compare actual Looker results with expected event data | — |

## Expected Results

- All policy general attributes match between ingested event and Looker query results:
- - x_cs_activity
- - x_cs_aig_attr
- - x_aig_action
- - x_aig_action_reason

## Notes

Migrated from TestRail C48664443. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > AI Gateway.
