---
schema_version: 1
id: TC-3496
title: AIG Events - Client Connection Dimensions Validation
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
    name: TestAigEventsEndToEnd::test_aig_events_client_connection_dimensions
traceability:
  covers:
  - C48664437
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

AIG Events - Client Connection Dimensions Validation

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Generate AIG v2 transaction event with client connection attributes (x_cs_dst_ip, x_cs_dst_port, x_cs_src_ip, x_cs_src_port, cs_host, x_cs_uri_path, cs_uri_port, cs_uri_query, cs_uri_scheme, cs_method, x_cs_http_version, x_cs_ai_prompt, x_cs_ai_model, sc_status, x_cs_url) | All client connection attributes match between ingested event and Looker query results: |
| 2 | Send event via EventForwarder gRPC OTLP to target environment | - x_cs_dst_ip, x_cs_dst_port, x_cs_src_ip, x_cs_src_port |
| 3 | Wait for event to appear in Trino/Iceberg tables | - cs_host, x_cs_uri_path, cs_uri_port, cs_uri_query, cs_uri_scheme |
| 4 | Query Looker API for the event using transaction_id and gateway_id filters | - cs_method, x_cs_http_version |
| 5 | Extract client connection dimension fields from query results | - x_cs_ai_prompt, x_cs_ai_model |
| 6 | Compare actual Looker results with expected event data | - sc_status, x_cs_url |

## Expected Results

- All client connection attributes match between ingested event and Looker query results:
- - x_cs_dst_ip, x_cs_dst_port, x_cs_src_ip, x_cs_src_port
- - cs_host, x_cs_uri_path, cs_uri_port, cs_uri_query, cs_uri_scheme
- - cs_method, x_cs_http_version
- - x_cs_ai_prompt, x_cs_ai_model
- - sc_status, x_cs_url

## Notes

Migrated from TestRail C48664437. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > AI Gateway.
