---
schema_version: 1
id: TC-3451
title: As a user, I should see daily_event_metrics_aggregate view display the events
product: Advanced Analytics
feature: Industry Benchmark View and Tables Industry Benchmark View
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2569097
  jira: []
---

## Objective

As a user, I should see daily_event_metrics_aggregate view display the events

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | event_timestamp_date | — |
| 2 | DATE | — |
| 3 | ns_tenant_id | — |
| 4 | INTEGER | — |
| 5 | distinct_risky_users | — |
| 6 | INTEGER | — |
| 7 | malware | — |
| 8 | INTEGER | — |
| 9 | blocked_malsite | — |
| 10 | INTEGER | — |
| 11 | dlp_policy_alerts | — |
| 12 | INTEGER | — |
| 13 | distinct_risky_users_bulk_upload | — |
| 14 | INTEGER | — |
| 15 | distinct_risky_users_bulk_download | — |
| 16 | INTEGER | — |
| 17 | distinct_risky_users_bulk_delete | — |
| 18 | INTEGER | — |
| 19 | distinct_risky_users_proximity | — |
| 20 | INTEGER | — |
| 21 | distinct_risky_users_risky_countries | — |
| 22 | INTEGER | — |
| 23 | distinct_risky_users_shared_credentials | — |
| 24 | INTEGER | — |
| 25 | distinct_risky_users_rare_event | — |
| 26 | INTEGER | — |
| 27 | application_events | — |
| 28 | INTEGER | — |
| 29 | total_distinct_sites | — |
| 30 | INTEGER | — |
| 31 | malware_percentage | — |
| 32 | FLOAT | — |
| 33 | malsite_percentage | — |
| 34 | FLOAT | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2569097. Source section: Looker functionality > Dashboard (Netskope Lib) > Industry Benchmarks > Industry Benchmark View and Tables > Industry Benchmark View.
