---
schema_version: 1
id: TC-3149
title: Verify Section Headings Display
product: Advanced Analytics
feature: NAA P2 Dashboard Advanced Analytics Training Resources
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2464199
  jira: []
---

## Objective

Verify Section Headings Display

## Preconditions

- Data should be populated in the Dashboard

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Advanced Analytics Training Resources dashboard. | All six section headings (1. New to Advanced Analytics, 2. Training Videos, 3. Top Dashboards, 4. Advanced Analytics Documentation, 5. Netskope Community, 6. Netskope Support Portal) are clearly visible and correctly numbered. |

## Expected Results

- All six section headings (1. New to Advanced Analytics, 2. Training Videos, 3. Top Dashboards, 4. Advanced Analytics Documentation, 5. Netskope Community, 6. Netskope Support Portal) are clearly visible and correctly numbered.

## Notes

Migrated from TestRail C2464199. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Advanced Analytics Training Resources.
