---
schema_version: 1
id: TC-3441
title: As a user, I should see the alert_malsite_aggregate ingested data from alert event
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
  - C2569087
  jira: []
---

## Objective

As a user, I should see the alert_malsite_aggregate ingested data from alert event

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Schema: | — |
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
| 14 | malsite_category | — |
| 15 | malsite_category | — |
| 16 | VARCHAR | — |
| 17 | aggregate on | — |
| 18 | alert_type | — |
| 19 | alert_type | — |
| 20 | VARCHAR | — |
| 21 | aggregate on | — |
| 22 | action | — |
| 23 | action | — |
| 24 | VARCHAR | — |
| 25 | aggregate on | — |
| 26 | distinct_sites | — |
| 27 | ARRAY | — |
| 28 | distinct values of `site` | — |
| 29 | data_processing_ts | — |
| 30 | TIMESTAMP | — |
| 31 | added after data aggregated | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2569087. Source section: Looker functionality > Dashboard (Netskope Lib) > Industry Benchmarks > Industry Benchmark View and Tables > Aggregation Table.
