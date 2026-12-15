---
schema_version: 1
id: TC-3614
title: NAA UI interactions — schedule create, verify and delete lifecycle
product: Advanced Analytics
feature: NAA UI
component: unassigned
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C51096783
  jira: []
---

## Objective

NAA UI interactions — schedule create, verify and delete lifecycle

## Preconditions

- The target dashboard renders in the embed; the operator may create schedules on the shared tenant (creation is self-cleaning — the schedule is deleted in the same run).

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Open DLP Incidents Status Monitoring. | The schedule is created, listed, and deleted without residue on the tenant. Email delivery of the scheduled report is verified separately (manual leg by design). |
| 2 | Create a schedule with a run-unique title. | — |
| 3 | Verify the schedule appears in the schedules list. | — |
| 4 | Delete it and verify it is gone. | — |

## Expected Results

- The schedule is created, listed, and deleted without residue on the tenant. Email delivery of the scheduled report is verified separately (manual leg by design).

## Notes

Migrated from TestRail C51096783. Source section: NAA UI.
