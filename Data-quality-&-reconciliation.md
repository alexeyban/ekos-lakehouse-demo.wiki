<!-- ekos-docs:managed -->
# Data quality & reconciliation

> Evidence collected 2026-10-21 16:35 UTC at pipeline commit `c86ac88`.

| Area | Result |  | Notes |
|---|---|---|---|
| [Source ↔ bronze reconciliation](Reconciliation-results) | 16 green, 0 diverged, 0 unverified | ✅ | planted controls missed: 0 |
| [dbt data tests](Data-quality-tests) | 123/123 passed | ✅ | 118 tests defined |
| [Code quality (lakehouse check)](Code-quality) | 6/7 metrics met | ❌ | lint |
| [Pipeline health](Pipeline-health) | healthy: 36 | ✅ |  |

## What is checked, and how

| Check | Layer | How |
|---|---|---|
| Reconciliation | source → bronze | row counts, then bucketed canonical checksums (V1–V3), with a planted one-row control that must be detected |
| Key uniqueness / not-null / relationships / accepted values | silver | dbt tests generated from source constraints, each naming its evidence |
| Grain uniqueness, measure reconciliation | gold | dbt tests generated with the mart |
| Lineage, test & doc coverage, drift, lint | code | `lakehouse check --lint` |
| Freshness, failures, unverified runs, schema pending | all | `lakehouse status` from run facts |

## Sign-off

_UAT / reconciliation sign-off: who verified, when, against which evidence run._
