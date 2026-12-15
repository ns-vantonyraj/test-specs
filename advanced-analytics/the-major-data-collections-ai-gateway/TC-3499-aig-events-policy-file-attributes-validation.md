---
schema_version: 1
id: TC-3499
title: AIG Events - Policy File Attributes Validation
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
    name: TestAigEventsEndToEnd::test_aig_events_policy_file_attributes
traceability:
  covers:
  - C48664440
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.023
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

AIG Events - Policy File Attributes Validation

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Generate AIG v2 transaction event with x_cs_objects array containing file attributes (created_at, id, mime_type, filename, object_id, purpose, bytes, type, expires_at) | All policy file attributes match between ingested event x_cs_objects array and Looker query results: |
| 2 | Send event via EventForwarder gRPC OTLP to target environment | - created_at, id, mime_type, filename |
| 3 | Wait for event to appear in Trino/Iceberg tables | - object_id, purpose, bytes |
| 4 | Query Looker API using aig_event_x_cs_objects view with transaction_id and gateway_id filters | - type, expires_at |
| 5 | Extract policy file attributes from nested array results | Note: Multiple rows expected if multiple objects present |
| 6 | Compare actual Looker results with expected event data for each object | — |

## Expected Results

- All policy file attributes match between ingested event x_cs_objects array and Looker query results:
- - created_at, id, mime_type, filename
- - object_id, purpose, bytes
- - type, expires_at
- Note: Multiple rows expected if multiple objects present

## Notes

Migrated from TestRail C48664440. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > AI Gateway.
