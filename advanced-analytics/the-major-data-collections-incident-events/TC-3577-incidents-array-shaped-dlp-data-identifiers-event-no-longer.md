---
schema_version: 1
id: TC-3577
title: Incidents - array-shaped dlp_data_identifiers event no longer aborts the incident batch write
product: Advanced Analytics
feature: The Major Data Collections Incident Events
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_incidents_tests.py
    name: TestIncidentEndToEnd::test_incident_dlp_data_identifiers_array_shape_ingested
traceability:
  covers:
  - C50116887
  jira:
  - id: ENG-1274618
    type: plan
  - id: DTE-9996
    type: plan
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: skipped
  last_duration_sec: 0.001
  consecutive_failures: 0
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 0
    since: '2026-12-15'
---

## Objective

Incidents - array-shaped dlp_data_identifiers event no longer aborts the incident batch write

## Preconditions

- The ENG-1274618 fixture pair (data/raven-incident-dlp-sourcecode-events.json) is ingested in setup_class of raven_incidents_tests.py under a unique sentinel user (raven_incident_src__@netskope.com) via gRPC service-dlp-incident: event A dlp_incident_id=2420054891979114994 carries array-shaped dlp_data_identifiers (content-inspection DLP-SourceCode profile; rides raw_json_data because the proto DlpRulesEntry.dlp_data_identifiers Struct cannot carry a top-level array); event B dlp_incident_id=2420054891979114995 carries the map-shaped control on the typed proto dlp_match_info field.
- Both events carry scope-neutral values otherwise, and the pair-ingestion gate (incidents.user = sentinel over 90 minutes) must pass first, proving the batch reached NAA BigQuery.
- The stack's incident pipeline must have the data-eng PR 1645 fix (DlpDataIdentifiersDeserializer) deployed; pre-fix, the array-shaped event aborts the IncidentFeatureFetcher batch write and neither event lands.

## Test Data

```json
{}
```

## Steps

_No steps recorded in TestRail._

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C50116887. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
