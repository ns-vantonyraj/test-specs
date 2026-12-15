---
schema_version: 1
id: TC-3628
title: Array-shaped dlp_data_identifiers folds into entity_name counts
product: Advanced Analytics
feature: The Major Data Collections Incident Events
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: deprecated
not_automatable_reason: TestRail marks this case not automatable (custom_automatable=0); the original
  reason was not recorded.
deprecated:
  reason: 'duplicate of TC-3621'
  since: '2026-12-15'
  superseded_by: TC-3621
automation:
  test_refs: []
traceability:
  covers:
  - C51096797
  jira: []
---

## Objective

Array-shaped dlp_data_identifiers folds into entity_name counts

## Preconditions

- data-eng PR 1645 DlpDataIdentifiersDeserializer is deployed; an incident event with array-shaped dlp_data_identifiers is present.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest the incident event with array-shaped dlp_data_identifiers. | The stored dlp_data_identifiers equals the folded entity_name-to-occurrence-count map (ENG-1274618). |
| 2 | Query dlp_incident_new for the stored dlp_data_identifiers. | — |

## Expected Results

- The stored dlp_data_identifiers equals the folded entity_name-to-occurrence-count map (ENG-1274618).

## Notes

Migrated from TestRail C51096797. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
