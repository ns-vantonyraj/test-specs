---
schema_version: 1
id: TC-3626
title: DLP fingerprint dimensions are queryable for incident events
product: Advanced Analytics
feature: The Major Data Collections Incident Events
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: not-automatable
not_automatable_reason: TestRail marks this case not automatable (custom_automatable=0); the original
  reason was not recorded.
automation:
  test_refs: []
traceability:
  covers:
  - C51096795
  jira: []
---

## Objective

DLP fingerprint dimensions are queryable for incident events

## Preconditions

- An incident event with fingerprint fields is present in dlp_incident_new.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest the incident event carrying the fingerprint fields. | dlp_fingerprint_classification, dlp_fingerprint_match and dlp_fingerprint_score are populated and queryable on the incident row. |
| 2 | Query dlp_incident_new for the three fingerprint dimensions. | — |

## Expected Results

- dlp_fingerprint_classification, dlp_fingerprint_match and dlp_fingerprint_score are populated and queryable on the incident row.

## Notes

Migrated from TestRail C51096795. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
