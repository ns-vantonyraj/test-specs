---
schema_version: 1
id: TC-3567
title: RBAC - CFW group-scoped admin sees every usergroup member regardless of UPN casing
product: Advanced Analytics
feature: RBACv3 RBAC misc tests
component: looker-integration
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_cfw_rbac_scope_usergroup_member_case
traceability:
  covers:
  - C50045280
  jira:
  - id: ENG-1252417
    type: plan
  - id: DTE-9984
    type: plan
---

## Objective

RBAC - CFW group-scoped admin sees every usergroup member regardless of UPN casing

## Preconditions

- The standing usergroup aws-usergroup-standing-rbac exists with two members: naa-aws-rbac-standing-ug-user@netskope.com (all-lowercase UPN) and NAA-AWS-RBAC-Standing-UG-User-Mixed@netskope.com (UPPERCASE-bearing UPN). A scoped-admin RBACv3 role with a user-group data scope including aws-usergroup-standing-rbac is assigned to the test admin (naa-automation-rbac@netskope.com). Events for BOTH members are ingested with scope-NEUTRAL app/OU/device values (no user/OU/freeform scope matches them), so only the group-scope branch can authorize the mixed-case member. Looker user attribute rbac = yes for the scoped admin

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | <ol> | The cloud_firewall_event query under the group-scoped admin returns exactly the two standing-group members regardless of UPN casing (case-insensitive set: naa-aws-rbac-standing-ug-user@netskope.com, NAA-AWS-RBAC-Standing-UG-User-Mixed@netskope.com) — no member dropped, no extra users leaked. |
| 2 | <li>Navigate to Looker as the group-scoped admin (user attribute rbac = yes)</li> | Pre-fix note (until the data-eng-aws#1406 lower() fix deploys to the stack's Looker): this view's RBAC group-scope filter compares the lowercase ur_normalized event column against the RAW usergroups-derived member list, so the mixed-case member is filtered out and only the lowercase member is visible — that failure IS the ENG-1230248 regression this test detects. |
| 3 | <li>Open the Explorer, model Netskope, explore cloud_firewall_event</li> | — |
| 4 | <li>Add field: cloud_firewall_event.user</li> | — |
| 5 | <li>Add filter: cloud_firewall_event.ns_tenant_id = &lt;tenant_id&gt;</li> | — |
| 6 | <li>Add filter: cloud_firewall_event.event_timestamp_date = last 90 minutes</li> | — |
| 7 | <li>Add filter: User Group = aws-usergroup-standing-rbac</li> | — |
| 8 | <li>Click Run</li> | — |
| 9 | <li>Verify the returned user set contains BOTH group members (case-insensitive): naa-aws-rbac-standing-ug-user@netskope.com and NAA-AWS-RBAC-Standing-UG-User-Mixed@netskope.com</li> | — |
| 10 | </ol> | — |

## Expected Results

- The cloud_firewall_event query under the group-scoped admin returns exactly the two standing-group members regardless of UPN casing (case-insensitive set: naa-aws-rbac-standing-ug-user@netskope.com, NAA-AWS-RBAC-Standing-UG-User-Mixed@netskope.com) — no member dropped, no extra users leaked.
- Pre-fix note (until the data-eng-aws#1406 lower() fix deploys to the stack's Looker): this view's RBAC group-scope filter compares the lowercase ur_normalized event column against the RAW usergroups-derived member list, so the mixed-case member is filtered out and only the lowercase member is visible — that failure IS the ENG-1230248 regression this test detects.

## Notes

Migrated from TestRail C50045280. Source section: Looker functionality > System & Integration Testing > RBACv3 > RBAC misc tests.
