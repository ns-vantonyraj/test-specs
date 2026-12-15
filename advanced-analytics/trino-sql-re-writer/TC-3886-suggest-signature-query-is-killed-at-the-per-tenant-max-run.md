---
schema_version: 1
id: TC-3886
title: Suggest-signature query is killed at the per-tenant max run time (EXPLORATORY)
product: Advanced Analytics
feature: Trino SQL Re-Writer
component: trino-sql-rewriter
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C51595871
  jira:
  - id: ENG-1463811
    type: plan
---

## Objective

Suggest-signature query is killed at the per-tenant max run time (EXPLORATORY)

## Preconditions

- STG01/NPE AWS tier; naa-pr-validation WF (or local pytest with NSFlight auth); tenant 107402 with dev-published suggest max run time (tenantMaxRunTime in suggest_rewrite_config.yaml); image >= 0.0.10-dte10256; PR 1639 (ENG-1463811) gateway deployed on the target tier

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Initialize Looker SDK against naa-looker NPE endpoint with tenant 107402 user attributes (tenant_id, dataset, trino_schema_ns, transaction_log_table). | (a) SKIP (inconclusive): kill not exercised — at STG01 data scale the 1d-windowed suggest scan finishes under the budget (data-scale catch-22). (b) FAIL: published max run time is a soft quota, not enforced. (c) FAIL: wrong failure mode — error carries no kill/timeout signature. (d) PASS: the gateway enforced the max run time as a hard kill (CALL system.runtime.kill_query observed gateway-side). |
| 2 | Build the probe SQL: base CTE aliased as the Looker view (alert_event) selecting from "icebergnaa"."ns_qe_tenant_107402"."alert", carrying the tenant predicate ns_tenant_id=107402 and the Looker suggest marker 1=1 -- no filter on 'alert_event.event_timestamp_date' in the CTE WHERE; outer SELECT ns_tenant_id ... GROUP BY 1 ORDER BY 1 LIMIT 1000. | — |
| 3 | Run the SQL single-attempt (max_retries=1) through the Looker SQL Runner on connection trino-compat-naa (the gateway path the rewriter sits in); one bounded retry only for the Looker non-JSON response-body transient. | — |
| 4 | Observe outcome: (a) query returns data under the budget; (b) query returns data over the budget; (c) query errors without a kill/timeout signature; (d) query errors with a kill/timeout/abort/terminate signature within budget+30s slack. | — |
| 5 | Gateway-side (manual): grep the naa-trino gateway log for the query's history_slug and check suggestDetected / suggestOutcome / suggestMaxRunTime. | — |

## Expected Results

- (a) SKIP (inconclusive): kill not exercised — at STG01 data scale the 1d-windowed suggest scan finishes under the budget (data-scale catch-22). (b) FAIL: published max run time is a soft quota, not enforced. (c) FAIL: wrong failure mode — error carries no kill/timeout signature. (d) PASS: the gateway enforced the max run time as a hard kill (CALL system.runtime.kill_query observed gateway-side).

## Notes

Migrated from TestRail C51595871. Source section: Trino SQL Re-Writer.
