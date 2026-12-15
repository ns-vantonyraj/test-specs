---
schema_version: 1
id: TC-3495
title: AIG Events - AI Provider Dimensions Validation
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
    name: TestAigEventsEndToEnd::test_aig_events_ai_provider_dimensions
traceability:
  covers:
  - C48664436
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.026
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

AIG Events - AI Provider Dimensions Validation

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Generate AIG v2 transaction event with AI provider attributes (x_ai_provider, x_rs_ai_token_usage_input, x_rs_ai_token_usage_output, x_rs_ai_token_usage_total, x_ai_schema) | All AI provider attributes match between ingested event and Looker query results: |
| 2 | Send event via EventForwarder gRPC OTLP to target environment | x_ai_provider |
| 3 | Wait for event to appear in Trino/Iceberg tables | x_rs_ai_token_usage_input |
| 4 | Query Looker API for the event using transaction_id and gateway_id filters | x_rs_ai_token_usage_output |
| 5 | Extract AI provider dimension fields from query results | x_rs_ai_token_usage_total |
| 6 | Compare actual Looker results with expected event data | x_ai_schema |

## Expected Results

- All AI provider attributes match between ingested event and Looker query results:
- x_ai_provider
- x_rs_ai_token_usage_input
- x_rs_ai_token_usage_output
- x_rs_ai_token_usage_total
- x_ai_schema

## Notes

Migrated from TestRail C48664436. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > AI Gateway.
