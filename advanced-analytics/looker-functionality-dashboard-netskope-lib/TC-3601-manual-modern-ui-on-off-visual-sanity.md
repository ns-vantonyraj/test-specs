---
schema_version: 1
id: TC-3601
title: 'Manual: Modern UI on/off visual sanity'
product: Advanced Analytics
feature: Looker functionality Dashboard (Netskope Lib)
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: not-automatable
not_automatable_reason: TestRail marks this case not automatable (custom_automatable=0); the original
  reason was not recorded.
automation:
  test_refs: []
traceability:
  covers:
  - C50965688
  jira: []
---

## Objective

Manual: Modern UI on/off visual sanity

## Preconditions

- Key NAA dashboards are accessible and the Modern UI toggle is available.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Review the key dashboards with Modern UI ON. | Dashboards are visually sane in both modes; no broken filter/table/KPI rendering. Manual — pixel judgment; the automated suites assert structure only. |
| 2 | Toggle Modern UI OFF and re-review: filters, tables, KPIs, custom-viz rendering fidelity. | — |

## Expected Results

- Dashboards are visually sane in both modes; no broken filter/table/KPI rendering. Manual — pixel judgment; the automated suites assert structure only.

## Notes

Migrated from TestRail C50965688. Source section: Looker functionality > Dashboard (Netskope Lib).
