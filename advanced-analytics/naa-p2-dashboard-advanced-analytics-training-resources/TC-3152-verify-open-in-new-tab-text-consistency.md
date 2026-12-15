---
schema_version: 1
id: TC-3152
title: Verify "Open in New Tab" Text Consistency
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
  - C2464202
  jira: []
---

## Objective

Verify "Open in New Tab" Text Consistency

## Preconditions

- Data should be populated in the Dashboard

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Advanced Analytics Training Resources dashboard. | All clickable links are prefixed with "Open in New Tab". |

## Expected Results

- All clickable links are prefixed with "Open in New Tab".

## Notes

Migrated from TestRail C2464202. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Advanced Analytics Training Resources.
