---
schema_version: 1
id: TC-3554
title: Excluded signature names never appear in Threat Names and malsite alert appears in Map but not
  Threat Names
product: Advanced Analytics
feature: NAA P1 Dashboard Threat Insights Map
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C49313911
  jira: []
---

## Objective

Excluded signature names never appear in Threat Names and malsite alert appears in Map but not Threat Names

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send events with alert_name = 'Patient Zero', 'Gen.Detect.By.NSCloudSandbox.tr', and 'Gen.Malware.Detect.By.StHeur', plus one alert_type='malsite' event | 1. None of the three excluded signature names appear in Threat Names results |
| 2 | Run a sanity query with apply_exclusion=False to confirm the excluded rows were actually ingested | 2. The malsite-type alert does not appear in Threat Names (its alert_type list excludes malsite) but does appear in the Map widget |
| 3 | Run the Threat Names widget query and the Map widget query | — |
| 4 | Assert the excluded names are absent from Threat Names and the malsite alert is absent from Threat Names but present in Map | — |

## Expected Results

- 1. None of the three excluded signature names appear in Threat Names results
- 2. The malsite-type alert does not appear in Threat Names (its alert_type list excludes malsite) but does appear in the Map widget

## Notes

Migrated from TestRail C49313911. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Insights Map.
