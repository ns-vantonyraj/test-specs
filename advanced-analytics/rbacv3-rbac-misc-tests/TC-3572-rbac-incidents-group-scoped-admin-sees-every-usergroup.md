---
schema_version: 1
id: TC-3572
title: RBAC - INCIDENTS group-scoped admin sees every usergroup member regardless of UPN casing
product: Advanced Analytics
feature: RBACv3 RBAC misc tests
component: looker-integration
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_incidents_rbac_scope_usergroup_member_case
traceability:
  covers:
  - C50045285
  jira:
  - id: ENG-1252417
    type: plan
  - id: DTE-9984
    type: plan
---

## Objective

RBAC - INCIDENTS group-scoped admin sees every usergroup member regardless of UPN casing

## Preconditions

- The standing usergroup aws-usergroup-standing-rbac exists with two members: naa-aws-rbac-standing-ug-user@netskope.com (all-lowercase UPN) and NAA-AWS-RBAC-Standing-UG-User-Mixed@netskope.com (UPPERCASE-bearing UPN). A scoped-admin RBACv3 role with a user-group data scope including aws-usergroup-standing-rbac is assigned to the test admin (naa-automation-rbac@netskope.com). Events for BOTH members are ingested with scope-NEUTRAL app/OU/device values (no user/OU/freeform scope matches them), so only the group-scope branch can authorize the mixed-case member. Looker user attribute rbac = yes for the scoped admin

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | <ol> | The incidents query under the group-scoped admin returns exactly the two standing-group members regardless of UPN casing (case-insensitive set: naa-aws-rbac-standing-ug-user@netskope.com, NAA-AWS-RBAC-Standing-UG-User-Mixed@netskope.com) — no member dropped, no extra users leaked. |
| 2 | <li>Navigate to Looker as the group-scoped admin (user attribute rbac = yes)</li> | This view's RBAC group-scope filter compares the RAW user column against the RAW member list (same casing both sides), so both members are visible pre- and post-fix; the test guards the ENG-1252417 follow-up from regressing this view. |
| 3 | <li>Open the Explorer, model Netskope, explore incidents</li> | — |
| 4 | <li>Add field: incidents.user</li> | — |
| 5 | <li>Add filter: incidents.ns_tenant_id = &lt;tenant_id&gt;</li> | — |
| 6 | <li>Add filter: incidents.event_timestamp_date = last 90 minutes</li> | — |
| 7 | <li>Add filter: User Group = aws-usergroup-standing-rbac</li> | — |
| 8 | <li>Click Run</li> | — |
| 9 | <li>Verify the returned user set contains BOTH group members (case-insensitive): naa-aws-rbac-standing-ug-user@netskope.com and NAA-AWS-RBAC-Standing-UG-User-Mixed@netskope.com</li> | — |
| 10 | </ol> | — |

## Expected Results

- The incidents query under the group-scoped admin returns exactly the two standing-group members regardless of UPN casing (case-insensitive set: naa-aws-rbac-standing-ug-user@netskope.com, NAA-AWS-RBAC-Standing-UG-User-Mixed@netskope.com) — no member dropped, no extra users leaked.
- This view's RBAC group-scope filter compares the RAW user column against the RAW member list (same casing both sides), so both members are visible pre- and post-fix; the test guards the ENG-1252417 follow-up from regressing this view.

## Notes

Migrated from TestRail C50045285. Source section: Looker functionality > System & Integration Testing > RBACv3 > RBAC misc tests.
