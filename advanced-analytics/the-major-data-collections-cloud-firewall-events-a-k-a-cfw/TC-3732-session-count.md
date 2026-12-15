---
schema_version: 1
id: TC-3732
title: Session Count
product: Advanced Analytics
feature: The Major Data Collections Cloud Firewall events a.k.a CFW events
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_cfw_tests.py
    name: TestRavenEndToEnd::test_cfw_session_count
traceability:
  covers:
  - C51318756
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: skipped
  last_duration_sec: 0.001
  consecutive_failures: 0
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 0
    since: '2026-12-15'
---

## Objective

Session Count

## Preconditions

- BLOCKED — the automation is marked expected-failure (re-skipped 2026-11 during the skip inventory;
- earlier xfails citing ENG-157059 back to 2026-01).
- Mechanism: the measure counts distinct `session_id`, and `session_id` is defined as the event's
- `app_session_id` column (netskope-qe/data-eng-aws repo, looker/model/Common_Models/Events/Base_Event.view)
- — but the `cfw` table has no session column at all, so the query fails in Trino with
- "Column 'cloud_firewall_event.app_session_id' cannot be resolved" (confirmed by a live validation
- run in 2026-11).
- History: ENG-151016 (2021, customer saw # Sessions = 0 on CFW events) -> ENG-157059 (2022) removed
- `network_session_id` from CFW events and promised to "use any other applicable field to keep track of
- session count" — that second half never landed. This TestRail case has had no steps since it was
- created in 2022 (as C1341037) and was moved verbatim during the 2026-11 suite consolidation.
- Product exposure today = none: no CFW dashboard uses this measure (the Cloud Firewall Discovery
- dashboard has 0 uses; the content files that do use the measure all query page/app/alert views), and
- the measure is marked hidden in the Cloud Firewall Events view extension, so it is not offered in the
- Explore field picker — only API queries (the automation) reach it.
- Decision point: (a) the backend team adds a session column to the cfw table (completing ENG-157059
- point 2) -> re-anchor the expected value by live run and un-xfail; or (b) CFW never carries session
- semantics -> deprecate this case. Open question for the AA product owner.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest the CFW test fixtures (netskope-qe/data-qe repo, data_qe/tests/raven_tests/data/raven-cfw-events.json). | `distinct_session_count` = 4. NOTE: currently unreachable — see preconditions. |
| 2 | The fixture events are attributed to three synthetic users: two named cfw_test… / test_cfw… and | Once the cfw table gains a session column, re-anchor the expected value by live run. |
| 3 | one IP-styled user 10.61.0.25. | — |
| 4 | In the Cloud Firewall Events explore, query the measure `distinct_session_count` (# Sessions), | — |
| 5 | filtered to the tenant, the event window, and those users. | — |
| 6 | Automation: netskope-qe/data-qe repo, data_qe/tests/raven_tests/raven_cfw_tests.py (test_cfw_session_count). | — |
| 7 | Assert the measure returns 4 — one per distinct application session across the fixture events. | — |

## Expected Results

- `distinct_session_count` = 4. NOTE: currently unreachable — see preconditions.
- Once the cfw table gains a session column, re-anchor the expected value by live run.

## Notes

Migrated from TestRail C51318756. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Cloud Firewall events a.k.a CFW events.
