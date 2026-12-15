---
schema_version: 1
id: TC-3589
title: Other Category dimension query — app event
product: Advanced Analytics
feature: Looker functionality ENG-1370562 other_categories column queries
component: looker-misc
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_looker_other_category_tests.py
    name: TestLookerOtherCategoryQuery::test_other_category_dimension_query_app_event
traceability:
  covers:
  - C50825455
  jira: []
---

## Objective

Other Category dimension query — app event

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest event with the scenario's ingest_overrides. | Shipped-dashboards canary for the ENG-1375136 fix: the Other Category dimension query on the app_event explore (AI Usage / AI Risk Assessment tiles and dashboard filters run on this path) executes and returns list results. Never ambiguous itself (app tables did not get the other_categories column), but it exercises the shared Other_Categories.view.lkml ${TABLE}.other_category reference the fix changed — a regression there turns this red. |

## Expected Results

- Shipped-dashboards canary for the ENG-1375136 fix: the Other Category dimension query on the app_event explore (AI Usage / AI Risk Assessment tiles and dashboard filters run on this path) executes and returns list results. Never ambiguous itself (app tables did not get the other_categories column), but it exercises the shared Other_Categories.view.lkml ${TABLE}.other_category reference the fix changed — a regression there turns this red.

## Notes

Migrated from TestRail C50825455. Source section: Looker functionality > ENG-1370562 other_categories column queries.
