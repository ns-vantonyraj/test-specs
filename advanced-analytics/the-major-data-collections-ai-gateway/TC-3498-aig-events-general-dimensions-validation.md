---
schema_version: 1
id: TC-3498
title: AIG Events - General Dimensions Validation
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
    name: TestAigEventsEndToEnd::test_aig_events_general_dimensions
traceability:
  covers:
  - C48664439
  jira: []
---

## Objective

AIG Events - General Dimensions Validation

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Generate AIG v2 transaction event with general attributes (x_rs_ai_conversation_id, x_cs_timestamp, x_rs_ai_response_id, x_ai_token_group, x_transaction_id) | All general attributes match between ingested event and Looker query results: |
| 2 | Send event via EventForwarder gRPC OTLP to target environment | - x_rs_ai_conversation_id |
| 3 | Wait for event to appear in Trino/Iceberg tables | - x_cs_timestamp (converted to YYYY-MM-DD HH:MM:SS format) |
| 4 | Query Looker API for the event using transaction_id and gateway_id filters | - x_rs_ai_response_id |
| 5 | Extract general dimension fields from query results | - x_ai_token_group |
| 6 | Convert timestamp fields to human-readable format | - x_transaction_id |
| 7 | Compare actual Looker results with expected event data | — |

## Expected Results

- All general attributes match between ingested event and Looker query results:
- - x_rs_ai_conversation_id
- - x_cs_timestamp (converted to YYYY-MM-DD HH:MM:SS format)
- - x_rs_ai_response_id
- - x_ai_token_group
- - x_transaction_id

## Notes

Migrated from TestRail C48664439. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > AI Gateway.
