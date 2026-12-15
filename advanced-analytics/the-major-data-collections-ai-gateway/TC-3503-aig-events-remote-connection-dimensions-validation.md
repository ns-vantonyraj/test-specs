---
schema_version: 1
id: TC-3503
title: AIG Events - Remote Connection Dimensions Validation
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
    name: TestAigEventsEndToEnd::test_aig_events_remote_connection_dimensions
traceability:
  covers:
  - C48664444
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.02
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

AIG Events - Remote Connection Dimensions Validation

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Generate AIG v2 transaction event with remote connection attributes | All remote connection attributes match between ingested event and Looker query results: |
| 2 | Send event via EventForwarder gRPC OTLP to target environment | "x_sr_dst_ip", |
| 3 | Wait for event to appear in Trino/Iceberg tables | "x_sr_dst_port", |
| 4 | Query Looker API for the event using transaction_id and gateway_id filters | "x_sr_src_ip", |
| 5 | Extract remote connection dimension fields from query results | "x_sr_src_port", |
| 6 | Compare actual Looker results with expected event data | "sr_host", |
| 7 | — | "x_sr_uri_path", |
| 8 | — | "sr_uri_query", |
| 9 | — | "sr_uri_scheme", |
| 10 | — | "sr_uri_port", |
| 11 | — | "x_sr_time_taken", |
| 12 | — | "rs_status", |
| 13 | — | "x_sr_url", |
| 14 | — | "x_rs_ai_response", |
| 15 | — | "x_rs_ai_model" |

## Expected Results

- All remote connection attributes match between ingested event and Looker query results:
- "x_sr_dst_ip",
- "x_sr_dst_port",
- "x_sr_src_ip",
- "x_sr_src_port",
- "sr_host",
- "x_sr_uri_path",
- "sr_uri_query",
- "sr_uri_scheme",
- "sr_uri_port",
- "x_sr_time_taken",
- "rs_status",
- "x_sr_url",
- "x_rs_ai_response",
- "x_rs_ai_model"

## Notes

Migrated from TestRail C48664444. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > AI Gateway.
