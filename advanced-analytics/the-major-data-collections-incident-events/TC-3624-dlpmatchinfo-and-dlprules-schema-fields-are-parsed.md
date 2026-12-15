---
schema_version: 1
id: TC-3624
title: dlpMatchInfo and dlpRules schema fields are parsed on incident rows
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
  - C51096793
  jira: []
---

## Objective

dlpMatchInfo and dlpRules schema fields are parsed on incident rows

## Preconditions

- The ENG-942347 incident (dlp_incident_id=1694087545593732194) is present in dlp_incident_new; GEF ships dlp_match_info as top-level parquet schema (ef-client#471).

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Query dlp_incident_new for the incident row. | All schema-derived dimensions are parsed and non-null — the NAA pipeline reads them from the top-level field or ns_unparsed_fields_json (ENG-942347). |
| 2 | Validate every Looker dimension derived from dlpMatchInfoSchema and dlpRulesSchema. | — |

## Expected Results

- All schema-derived dimensions are parsed and non-null — the NAA pipeline reads them from the top-level field or ns_unparsed_fields_json (ENG-942347).

## Notes

Migrated from TestRail C51096793. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
