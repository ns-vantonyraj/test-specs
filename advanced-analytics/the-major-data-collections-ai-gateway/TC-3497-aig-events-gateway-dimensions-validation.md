---
schema_version: 1
id: TC-3497
title: AIG Events - Gateway Dimensions Validation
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
    name: TestAigEventsEndToEnd::test_aig_events_gateway_dimensions
traceability:
  covers:
  - C48664438
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 60.159
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

AIG Events - Gateway Dimensions Validation

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Generate AIG v2 transaction event with gateway attributes (x_aig_gateway_version, x_aig_gateway_id, x_aig_gateway_name) | All gateway attributes match between ingested event and Looker query results: |
| 2 | Inject test-specific gateway identifiers for tracking | - x_aig_gateway_version |
| 3 | Send event via EventForwarder gRPC OTLP to target environment | - x_aig_gateway_id |
| 4 | Wait for event to appear in Trino/Iceberg tables | - x_aig_gateway_name |
| 5 | Query Looker API for the event using transaction_id and gateway_id filters | — |
| 6 | Extract gateway dimension fields from query results | — |
| 7 | Compare actual Looker results with expected event data | — |

## Expected Results

- All gateway attributes match between ingested event and Looker query results:
- - x_aig_gateway_version
- - x_aig_gateway_id
- - x_aig_gateway_name

## Notes

Migrated from TestRail C48664438. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > AI Gateway.
