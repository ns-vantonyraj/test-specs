---
schema_version: 1
id: TC-3629
title: 'Alert schema: the 55 new columns carry ingested values'
product: Advanced Analytics
feature: Schema Evolution ENG-1416342 alert table 55 fields (schema evolution)
component: schema-evolution
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_alert_schema_tests.py
    name: TestAlertSchemaEvolution::test_alert_schema_columns_populated
traceability:
  covers:
  - C51300124
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 0.948
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Alert schema: the 55 new columns carry ingested values

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest event with the scenario's ingest_overrides. | TC-INT-01 — alert event carrying all 55 ENG-1416342 raw keys: every new column on ns_qe_tenant_.alert carries the exact injected value — Group 3 fallback-arm strings; raw-key mappings (sub_scenario "8443", sessionid "73501" -> 73501, dlp_scan_failed "true" -> true, os_family "Windows,Linux" -> ["Windows","Linux"], data_classification_label "PII,PCI" -> ["PII","PCI"]); the dual-read columns (process_name and ns_mladm both "eng1416342-proc.exe", ns_mlada from process_path); booleans (malware_retention_download) and the yes/no-string conversion (malware_child_file_detection "no" -> false, finding F5) and the cve_id two-element array. |

## Expected Results

- TC-INT-01 — alert event carrying all 55 ENG-1416342 raw keys: every new column on ns_qe_tenant_.alert carries the exact injected value — Group 3 fallback-arm strings; raw-key mappings (sub_scenario "8443", sessionid "73501" -> 73501, dlp_scan_failed "true" -> true, os_family "Windows,Linux" -> ["Windows","Linux"], data_classification_label "PII,PCI" -> ["PII","PCI"]); the dual-read columns (process_name and ns_mladm both "eng1416342-proc.exe", ns_mlada from process_path); booleans (malware_retention_download) and the yes/no-string conversion (malware_child_file_detection "no" -> false, finding F5) and the cve_id two-element array.

## Notes

Migrated from TestRail C51300124. Source section: Schema Evolution > ENG-1416342 alert table 55 fields (schema evolution).
