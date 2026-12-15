# Reports

Analysis output, not source of truth. Every file here is regenerable from the
repos it names; nothing in a report has been applied to a spec.

| report | scope | regenerate with |
|---|---|---|
| `dedup-2026-12-14.md` | 10,185 tests across `data_qe`, `dem-forge`, `mf-ai-insights` | `rail2git dedup --repo <each> --out DIR` |

Clusters are one-per-shared-fact, so a cluster names the evidence (a shared case
id or a shared test name) rather than implying transitive similarity. `merge`,
`parameterize` and `review` are recommendations: `review` clusters carry only a
name-similarity signal and should be read, not acted on mechanically.

The JSON form (`dedup.json`) is ~6 MB per run and is deliberately not committed;
regenerate it when you need to filter by cluster programmatically.
