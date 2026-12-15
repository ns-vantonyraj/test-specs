---
schema_version: 1
id: TC-1537
title: Transactions - check 'RTP Action'   dimension should match to the correct rtp_action
product: Advanced Analytics
feature: The Major Data Collections Transaction events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: api
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2298674
  jira: []
---

## Objective

Transactions - check 'RTP Action'   dimension should match to the correct rtp_action

## Preconditions

- Ingest the transaction data to the  with rtp_action and rtp_policy value

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Waiting the txn v3 pipeline finish | rtp_action / rtp_policy's value should match to the txn event payload which PDV sent |
| 2 | Open the looker and check the rtp_action / rtp_policy dimension under the Looker. | — |

## Expected Results

- rtp_action / rtp_policy's value should match to the txn event payload which PDV sent

## Notes

Migrated from TestRail C2298674. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Transaction events.
