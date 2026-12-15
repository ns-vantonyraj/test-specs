---
schema_version: 1
id: TC-3440
title: As a user, I should see the alert_user_risk_aggregate ingested data from alert event
product: Advanced Analytics
feature: Industry Benchmark View and Tables Aggregation Table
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
  - C2569086
  jira: []
---

## Objective

As a user, I should see the alert_user_risk_aggregate ingested data from alert event

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Schema : | — |
| 2 | field name | — |
| 3 | source field name | — |
| 4 | type | — |
| 5 | note | — |
| 6 | ns_tenant_id | — |
| 7 | ns_tenant_id | — |
| 8 | INTEGER | — |
| 9 | aggregate on | — |
| 10 | event_timestamp_date | — |
| 11 | event_timestamp_date | — |
| 12 | TIMESTAMP | — |
| 13 | aggregate on | — |
| 14 | partitioned by DAY | — |
| 15 | alert_type | — |
| 16 | alert_type | — |
| 17 | VARCHAR | — |
| 18 | aggregate on | — |
| 19 | alert_name | — |
| 20 | alert_name | — |
| 21 | VARCHAR | — |
| 22 | aggregate on | — |
| 23 | action | — |
| 24 | action | — |
| 25 | VARCHAR | — |
| 26 | aggregate on | — |
| 27 | distinct_ur_normalized | — |
| 28 | ur_normalized | — |
| 29 | ARRAY | — |
| 30 | distinct values of `ur_normalized`. later used to generate distinct_risky_users | — |
| 31 | distinct_local_md5 | — |
| 32 | local_md5 | — |
| 33 | ARRAY | — |
| 34 | distinct values of `local_md5` | — |
| 35 | distinct_sites | — |
| 36 | site | — |
| 37 | ARRAY | — |
| 38 | distinct values of `site` | — |
| 39 | sum_alerts | — |
| 40 | count | — |
| 41 | INTEGER | — |
| 42 | SUM(count) | — |
| 43 | data_processing_ts | — |
| 44 | TIMESTAMP | — |
| 45 | time data was processed | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2569086. Source section: Looker functionality > Dashboard (Netskope Lib) > Industry Benchmarks > Industry Benchmark View and Tables > Aggregation Table.
