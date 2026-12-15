---
schema_version: 1
id: TC-3580
title: RBAC usergroup change - group membership propagates to the per-tenant usergroups iceberg table
  in the latest DAG snapshot
product: Advanced Analytics
feature: RBACv3 Usergroups
component: looker-integration
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_rbac_usergroup_change_tests.py
    name: TestRBACUsergroupChangePropagation::test_usergroup_change_propagates_to_tenant_table
traceability:
  covers:
  - C50388786
  jira:
  - id: ENG-1214814
    type: plan
---

## Objective

RBAC usergroup change - group membership propagates to the per-tenant usergroups iceberg table in the latest DAG snapshot

## Preconditions

- <p>Standing resources on stg01 tenant 35120 (created idempotently in setup_class of raven_rbac_usergroup_change_tests.py): per-leg standing users naa-rbac-ug-change-group@netskope.com (group leg) and naa-rbac-ug-change-ou@netskope.com (OU leg), plus groups naa-rbac-ug-change-old / naa-rbac-ug-change-new and OUs naa-rbac-ug-change-ou-old / naa-rbac-ug-change-ou-new. Separate users per leg so each leg proves its own change (a shared user with both legs writing the same NEW pair made the second leg a no-op that could pass on the first leg's batch — Copilot review, PR #4811).</p><p>The adsync addon update (NAARBACHelper.create_user, method=update) is FULL-RECORD REPLACE, not a patch: every update posts the complete ou/groups/enabled record, so an update that omits user_group_list or user_ou silently WIPES that field. Every trigger in the test therefore carries both fields explicitly (observed live: run 2026-10-06 #181's baseline update without user_ou cleared the OU a prior run had set).</p><p>The group-leg baseline gate has passed (OLD group verified in the current latest snapshot — see the baseline TC). The OU leg mutates its OWN standing user, so neither leg's batch can satisfy the other leg's poll. The change window is recorded immediately before the update call because the helper re-checks directory visibility after sending the mutation, and a window captured after the call could exclude a batch stamped during the call.</p><p>The umapi/rbac_v3 DAG that loads the per-tenant usergroups/userou iceberg tables runs on an ~1-hour schedule (scheduled batches stamp exactly HH:00:00.000000; a manually triggered run stamps at its own run time with ms precision and completes in ~90s). The test cannot trigger the DAG itself: for a fast pass, manually trigger the umapi DAG on stg01 once the leg's poll shows "not yet satisfied ... retrying in 60s"; otherwise budget --naa_timeout 240 for the scheduled cadence (the baseline-gate wait alone can consume ~55 of the default 90 minutes — run 2026-10-06 17:17 failed purely on this budget arithmetic while the propagation itself succeeded at the 01:46 batch).</p><p>Looker trino-compat-naa connection available for the per-tenant iceberg dataset ns_qe_tenant_35120; every poll logs the exact SQL + result rows so a failure leaves the reproducing query in the log.</p>

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Run raven_rbac_usergroup_change_tests.py against stg01; wait for the group-leg baseline gate to pass | <p>After the group leg moves its standing user to the NEW group via the directory, the LATEST tenant snapshot of icebergnaa.ns_qe_tenant_35120.usergroups holds exactly {naa-rbac-ug-change-new} for user naa-rbac-ug-change-group@netskope.com — the NEW group present, the OLD group absent, and a row stamped data_processing_ts after the leg's own change window (captured immediately BEFORE the adsync update call).</p><p>A snapshot retaining BOTH old and new groups fails regardless of row order (same-stamp row order is undefined in SQL); a newer snapshot that omits the user fails (the tenant-wide max subquery cannot be satisfied by an older snapshot's row); a stale pre-change row can never satisfy the poll. If the ENG-1214814 / data-eng-aws#1416 execDateFilter over-prunes the rbac_v3/umapi load, the tenant is silently skipped and this fails on the stale snapshot — the exact regression the test exists to catch.</p> |
| 2 | Observe the CHANGE (group) log line: the adsync update moves naa-rbac-ug-change-group@netskope.com from naa-rbac-ug-change-old to naa-rbac-ug-change-new (OU preserved at naa-rbac-ug-change-ou-old) | — |
| 3 | Manually trigger the umapi DAG on stg01 while the poll shows "not yet satisfied ... retrying in 60s" (or wait for the hourly scheduled run) | — |
| 4 | Verify the poll SQL returns a row: SELECT user_id, group_id, data_processing_ts FROM icebergnaa.ns_qe_tenant_35120.usergroups WHERE ns_tenant_id = 35120 AND user_id = 'naa-rbac-ug-change-group@netskope.com' AND group_id = 'naa-rbac-ug-change-new' AND data_processing_ts > timestamp '<leg change window UTC>' ORDER BY data_processing_ts DESC LIMIT 1 | — |
| 5 | Verify the latest-snapshot assertion: the same user's rows at data_processing_ts = (SELECT max(data_processing_ts) FROM ... WHERE ns_tenant_id = 35120) hold the group set EXACTLY {naa-rbac-ug-change-new} — OLD absent, NEW present | — |

## Expected Results

- <p>After the group leg moves its standing user to the NEW group via the directory, the LATEST tenant snapshot of icebergnaa.ns_qe_tenant_35120.usergroups holds exactly {naa-rbac-ug-change-new} for user naa-rbac-ug-change-group@netskope.com — the NEW group present, the OLD group absent, and a row stamped data_processing_ts after the leg's own change window (captured immediately BEFORE the adsync update call).</p><p>A snapshot retaining BOTH old and new groups fails regardless of row order (same-stamp row order is undefined in SQL); a newer snapshot that omits the user fails (the tenant-wide max subquery cannot be satisfied by an older snapshot's row); a stale pre-change row can never satisfy the poll. If the ENG-1214814 / data-eng-aws#1416 execDateFilter over-prunes the rbac_v3/umapi load, the tenant is silently skipped and this fails on the stale snapshot — the exact regression the test exists to catch.</p>

## Notes

Migrated from TestRail C50388786. Source section: Looker functionality > System & Integration Testing > RBACv3 > Usergroups.
