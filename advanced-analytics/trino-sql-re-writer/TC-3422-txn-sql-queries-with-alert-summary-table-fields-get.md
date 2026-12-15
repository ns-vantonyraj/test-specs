---
schema_version: 1
id: TC-3422
title: '[txn] sql queries with alert_summary table fields get rewritten.'
product: Advanced Analytics
feature: Trino SQL Re-Writer
component: trino-sql-rewriter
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
  - C2560598
  jira: []
---

## Objective

[txn] sql queries with alert_summary table fields get rewritten.

## Preconditions

- TrinoSQL Rewriter service is enabled on tenant

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to looker Page explorer | Looker query should run without any error. |
| 2 | select columns from the page summary table in exploerer. | Compare the value return by the looker result with Athena result. |
| 3 | run the query. | trino gateway log should show the query is re-written and redirected txn event summary table. |
| 4 | connect to Athena and run the same query on athena page table. | — |

## Expected Results

- Looker query should run without any error.
- Compare the value return by the looker result with Athena result.
- trino gateway log should show the query is re-written and redirected txn event summary table.

## Notes

Migrated from TestRail C2560598. Source section: Trino SQL Re-Writer.
