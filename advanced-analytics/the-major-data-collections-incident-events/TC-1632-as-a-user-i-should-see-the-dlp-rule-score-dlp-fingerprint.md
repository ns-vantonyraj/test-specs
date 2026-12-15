---
schema_version: 1
id: TC-1632
title: As a user, I should see the dlp_rule_score/dlp_fingerprint_score cast Long even provide integer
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
    name: TestIncidentEndToEnd::test_dlp_rule_score_dlp_fingerprint_score_incident
traceability:
  covers:
  - C2442037
  jira: []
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

As a user, I should see the dlp_rule_score/dlp_fingerprint_score cast Long even provide integer

## Preconditions

- Ref:https://netskope.atlassian.net/browse/ENG-627328
- Bring this format
- "dlp_match_info": [
- {
- "dlp_action": "irmProtect 5",
- "dlp_forensic_id": 0,
- "dlp_policy": "Blue - OneDrive EDM HC Labeling",
- "dlp_policy_hash": "Blue - OneDrive EDM HC Labeling_6_179",
- "dlp_profile_name": "data-qe-PII-EDM-MIP",
- "dlp_rules": [
- {
- "dlp_data_identifiers": {
- "autodict\/id_39_1": 4,
- "custom\/c631a3a4089839dcac1e7684ff9a937cf": 4
- },
- "dlp_incident_rule_count": 4,
- "dlp_rule_name": "EDM-TDA-LastName_AcctNum-MIP",
- "dlp_rule_score": 8,
- "dlp_rule_severity": "Medium",
- "dlp_unique_count": 4,
- "is_unique_count": true,
- "weighted": false
- }
- ],
- "dlp_scan_type": "Retroactive"
- }
- ],

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | Check Bigquery |
| 2 | — | SELECT ns_tenant_id,dlp_fingerprint_score,dlp_rule_score, dlp_forensic_id,data_processing_ts, timestamp FROM data-qe.events_qe.incident_v3  where dlp_forensic_id in (5566,0) and ns_tenant_id =1016 LIMIT 10 |
| 3 | — | The dlp_fingerprint_score,dlp_rule_score, dlp_forensic_id,data_processing_ts should consume from GEF to the NAA Bigquery |

## Expected Results

- Check Bigquery
- SELECT ns_tenant_id,dlp_fingerprint_score,dlp_rule_score, dlp_forensic_id,data_processing_ts, timestamp FROM data-qe.events_qe.incident_v3  where dlp_forensic_id in (5566,0) and ns_tenant_id =1016 LIMIT 10
- The dlp_fingerprint_score,dlp_rule_score, dlp_forensic_id,data_processing_ts should consume from GEF to the NAA Bigquery

## Notes

Migrated from TestRail C2442037. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
