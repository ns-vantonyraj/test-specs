---
schema_version: 1
id: TC-3166
title: 'Section 6: Netskope Support Portal - Verify Email Link Functionality'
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
  - C2464216
  jira: []
---

## Objective

Section 6: Netskope Support Portal - Verify Email Link Functionality

## Preconditions

- Data should be populated in the Dashboard

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Click on the " support@netskope.com " email address (if it's a clickable mailto link). | The default email client opens with " support@netskope.com " pre-filled in the 'To:' field. |

## Expected Results

- The default email client opens with " support@netskope.com " pre-filled in the 'To:' field.

## Notes

Migrated from TestRail C2464216. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Advanced Analytics Training Resources.
