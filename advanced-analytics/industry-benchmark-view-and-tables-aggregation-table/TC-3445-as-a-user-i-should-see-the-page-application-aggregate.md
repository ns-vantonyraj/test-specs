---
schema_version: 1
id: TC-3445
title: As a user, I should see the page_application_aggregate ingested data from Page event
product: Advanced Analytics
feature: Industry Benchmark View and Tables Aggregation Table
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2569091
  jira: []
---

## Objective

As a user, I should see the page_application_aggregate ingested data from Page event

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
| 2 | event_timestamp_date | — |
| 3 | TIMESTAMP | — |
| 4 | ns_tenant_id | — |
| 5 | INTEGER | — |
| 6 | aggregate on | — |
| 7 | app | — |
| 8 | STRING | — |
| 9 | aggregate on | — |
| 10 | data_processing_ts | — |
| 11 | TIMESTAMP | — |
| 12 | added after data aggregated | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2569091. Source section: Looker functionality > Dashboard (Netskope Lib) > Industry Benchmarks > Industry Benchmark View and Tables > Aggregation Table.
