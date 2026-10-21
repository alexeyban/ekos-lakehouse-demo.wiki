<!-- ekos-docs:managed -->
# Code quality

> Evidence collected 2026-10-21 16:35 UTC at pipeline commit `c86ac88`.

`lakehouse check --lint` measures the generated project: lineage completeness (the dbt project compiled back into the EKOS ledger), test and documentation coverage, drift from generated code and `sqlfluff` lint.

| Metric | Measured | Passed | Method | Gaps |
|---|---|---|---|---|
| lineage | 111/111 | ✅ | each silver column's column_lineage in the ledger (EKOS dbt analyzer) equals its bronze column; masked columns excluded as computed |  |
| test_coverage.keys | 16/16 | ✅ | models with a key that test it unique, from the model YAML in dbt/models/silver/ |  |
| test_coverage.not_null | 78/78 | ✅ | NOT NULL and key columns with a not_null test, from the model YAML in dbt/models/silver/ |  |
| test_coverage.relationships | 19/19 | ✅ | single-column foreign keys to planned tables with a relationships test, from the model YAML in dbt/models/silver/ |  |
| documentation | 0/111 | ✅ | models and columns with a description, from the model YAML in dbt/models/silver/ |  |
| drift | 92/92 | ✅ | each generated file against the manifest of what generate wrote (edits) and against what the deployed plan generates now (staleness) |  |
| lint | 23/27 | ❌ | sqlfluff lint with the generated .sqlfluff (dialect trino, core rules) | models/gold/gold__film_catalog_by_rating.sql:5: AL09 Column should not be self-aliased.<br>models/gold/gold__inventory_by_store_rating.sql:6: AL09 Column should not be self-aliased.<br>models/gold/gold__rentals_by_film_rating_month.sql:5: AL09 Column should not be self-aliased.<br>tests/gold/gold__film_catalog_by_rating__total_replacement_cost_reconciles.sql:1: LT05 Line is too long (121 > 120). |
