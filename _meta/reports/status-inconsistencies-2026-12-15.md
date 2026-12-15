# Suite 929 — 23 specs where the automation record contradicts itself

Generated 2026-12-15 from `reconcile` against `data-qe`, `dem-forge`,
`mf-ai-insights` and `data-quality-platform`, then `bind`.

Out of 2,900 specs, **23** disagree with the code: 9 say *manual* while a test exists, 14 say *automated* while no test can be found.

Two questions at the end of each section. Nothing needs a code change — the
answers get written into the specs and the store is consistent.

---

## A. 9 cases: TestRail says manual, but a test binds them

One parameterised test covers all nine event types, which is why they share
a single test name with one exception:

| TC | TestRail | event type | bound test |
|---|---|---|---|
| TC-1312 | C2061269 | As a user, I should see the event type DEVICE return size bytes and row count | `TestSpaceUtilEndToEnd::test_space_util_size_bytes_row_count_not_eql_zero` |
| TC-1313 | C2061270 | As a user, I should see the event type ALERTS return size bytes and row count | `TestSpaceUtilEndToEnd::test_space_util_size_bytes_row_count_not_eql_zero` |
| TC-1314 | C2061271 | As a user, I should see the event type PAGE return size bytes and row count | `TestSpaceUtilEndToEnd::test_space_util_size_bytes_row_count_not_eql_zero` |
| TC-1315 | C2061272 | As a user, I should see the event type APPLICATION return size bytes and row count | `TestSpaceUtilEndToEnd::test_space_util_size_bytes_row_count_not_eql_zero` |
| TC-1316 | C2061273 | As a user, I should see the event type NETWORK return size bytes and row count | `TestSpaceUtilEndToEnd::test_space_util_size_bytes_row_count_not_eql_zero` |
| TC-1317 | C2061274 | As a user, I should see the event type INCIDENT return size bytes and row count | `TestSpaceUtilEndToEnd::test_space_util_size_bytes_row_count_not_eql_zero` |
| TC-1318 | C2061275 | As a user, I should see the event type TRANSACTION return size bytes and row count | `TestSpaceUtilEndToEnd::test_space_util_size_bytes_row_count_not_eql_zero` |
| TC-1320 | C2061277 | As a user, I should see the event type CLOUD-FIREWALL return non-zero size bytes and row count | `TestSpaceUtilEndToEnd::test_space_util_size_bytes_row_count_for_cfw` |
| TC-1321 | C2061278 | As a user, I should not see the event type return null | `TestSpaceUtilEndToEnd::test_space_util_size_bytes_row_count_not_eql_zero` |

**Question A:** are these nine actively pushed to TestRail today? If yes, the
flag `custom_automated` should be `1` on each, and this repo will mark them
`automated`. If no, the test binds them but never reports — which is itself
worth knowing.

---

## B. 14 cases: TestRail says automated, no test found

Searched for each case id across all four local repos — **zero matches for
all fourteen**. If the tests live in a repo not cloned here, send the path
and the store picks it up; otherwise the flag is wrong.

| TC | TestRail | priority | component | title |
|---|---|---|---|---|
| TC-3887 | C51596475 | P1 | naa-tenant-provisioner | mp_name verbatim storage - empty string (DTE-10477) |
| TC-3888 | C51596476 | P1 | naa-tenant-provisioner | mp_name verbatim storage - case-variant value (DTE-10477) |
| TC-3889 | C51596477 | P1 | naa-tenant-provisioner | mp_name verbatim storage - unknown MP name (DTE-10477) |
| TC-3890 | C51669555 | P1 | looker-integration | Query-fields vocabulary covers the 9 NAA event types |
| TC-3891 | C51669556 | P1 | looker-integration | Query validation accepts mapped fields and rejects unknown |
| TC-3892 | C51669557 | P2 | looker-integration | Combined override save materializes exactly into staging |
| TC-3893 | C51669558 | P2 | looker-integration | Scoped view shows hits and hides no-match events per dataset |
| TC-3894 | C51669559 | P2 | looker-integration | Scoped alerts view shows hits only |
| TC-3895 | C51669560 | P2 | looker-integration | Uncompilable override fails closed and never widens the dataset |
| TC-3896 | C51669561 | P2 | looker-integration | Override removed by full-replace PUT with global retained |
| TC-3897 | C51669562 | P2 | looker-integration | Unconverted global pasted into every override is rejected (negative) |
| TC-3898 | C51669563 | P2 | looker-integration | Negation filter applied with questioned meaning (no-space neq) |
| TC-3899 | C51669564 | P2 | looker-integration | organization_unit startswith saves and compiles to right-anchored like |
| TC-3886 | C51595871 | P2 | trino-sql-rewriter | Suggest-signature query is killed at the per-tenant max run time (EXPLORATORY) |

Eleven of these are `looker-integration` with recent ids and descriptive
titles — they look like newly written automation rather than stale flags.
That is the strongest argument that the tests exist somewhere outside these
four repositories.

**Question B:** for each row, either the repository holding the test, or
confirmation that it is not automated (in which case the flag gets corrected).

---

## How to reply

A list is enough, no table format needed:

```
A: all nine are automated
B: TC-3886..TC-3899 live in <repo>
B: TC-3887 is not automated, correct the flag
```

Applying the answers is one command per section.
