---
schema_version: 1
id: TC-3593
title: Endpoint event explore serves an 'app' dimension query
product: Advanced Analytics
feature: Schema Evolution ENG-1344184 epdlp 'app' column (schema evolution)
component: schema-evolution
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_looker_epdlp_app_tests.py
    name: TestLookerEpdlpApp::test_endpoint_event_app_dimension_query
traceability:
  covers:
  - C50955392
  jira: []
---

## Objective

Endpoint event explore serves an 'app' dimension query

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest event with the scenario's ingest_overrides. | TC-LOOKER-01 (ENG-1370562 guard): the endpoint_event explore serves an `app` dimension query (fields=endpoint_event.app, 7-day event_timestamp_date, tenant filter) and returns list results. While the view has no `app` dimension (tracked Looker gap — PR #1530 does not include LookML), this skips with that reason; once the dimension lands it hard-fails on any Looker 4xx — the ENG-1370562 ambiguity signature. |

## Expected Results

- TC-LOOKER-01 (ENG-1370562 guard): the endpoint_event explore serves an `app` dimension query (fields=endpoint_event.app, 7-day event_timestamp_date, tenant filter) and returns list results. While the view has no `app` dimension (tracked Looker gap — PR #1530 does not include LookML), this skips with that reason; once the dimension lands it hard-fails on any Looker 4xx — the ENG-1370562 ambiguity signature.

## Notes

Migrated from TestRail C50955392. Source section: Schema Evolution > ENG-1344184 epdlp 'app' column (schema evolution).
