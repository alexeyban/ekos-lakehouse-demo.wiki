<!-- ekos-docs:managed -->
# dbt docs

The dbt project's own documentation site — every silver and gold model with its columns, the warehouse's column types, tests, compiled SQL and the lineage graph:

**[Open dbt docs](https://alexeyban.github.io/ekos-lakehouse-demo/)** (GitHub Pages)

It is generated from this pipeline with `dbt docs generate --static` (dbt-core 1.12.6, dbt-trino) against the sandbox warehouse, so `catalog.json` carries the column types Trino reports for every bronze, silver and gold table. It is a single self-contained page: the manifest and catalog are embedded, nothing else is loaded.

To regenerate (from the pipeline's `dbt/` directory, with the sandbox running):

```bash
dbt docs generate --static --target-path target/docs-site
# publish target/docs-site/static_index.html as index.html on the gh-pages branch
```

This page is written by hand: `lakehouse-docs` keeps it, and the wiki publisher carries it.
