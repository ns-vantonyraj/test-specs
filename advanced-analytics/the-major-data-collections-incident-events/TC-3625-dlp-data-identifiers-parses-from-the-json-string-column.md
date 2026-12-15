---
schema_version: 1
id: TC-3625
title: dlp_data_identifiers parses from the JSON string column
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
  - C51096794
  jira: []
---

## Objective

dlp_data_identifiers parses from the JSON string column

## Preconditions

- The ENG-942347 incident is present in dlp_incident_new.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Query dlp_incident_new for the incident row. | dlp_data_identifiers is non-null and carries at least one rule entry per ingested rule (ENG-942347). |
| 2 | Verify dlp_match_info and dlp_rules are non-null. | — |
| 3 | Verify dlp_data_identifiers converts from the JSON string to array>. | — |

## Expected Results

- dlp_data_identifiers is non-null and carries at least one rule entry per ingested rule (ENG-942347).

## Notes

Migrated from TestRail C51096794. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
