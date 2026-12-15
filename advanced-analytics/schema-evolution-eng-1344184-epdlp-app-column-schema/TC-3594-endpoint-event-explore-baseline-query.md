---
schema_version: 1
id: TC-3594
title: Endpoint event explore baseline query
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
    name: TestLookerEpdlpApp::test_endpoint_event_explore_baseline_query
traceability:
  covers:
  - C50955393
  jira: []
---

## Objective

Endpoint event explore baseline query

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest event with the scenario's ingest_overrides. | TC-LOOKER-02: the endpoint_event explore baseline (no app dimension — a plain existing-dimension query) still executes and returns list results. Guards the whole explore against a future `app` LookML change breaking the view (the ENG-1370562 blast radius was explore-wide; one failing tile fails the dashboard PDF / scheduled report). |

## Expected Results

- TC-LOOKER-02: the endpoint_event explore baseline (no app dimension — a plain existing-dimension query) still executes and returns list results. Guards the whole explore against a future `app` LookML change breaking the view (the ENG-1370562 blast radius was explore-wide; one failing tile fails the dashboard PDF / scheduled report).

## Notes

Migrated from TestRail C50955393. Source section: Schema Evolution > ENG-1344184 epdlp 'app' column (schema evolution).
