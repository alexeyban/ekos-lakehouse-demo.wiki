<!-- ekos-docs:managed -->
# Bronze

A faithful, append-only copy of each source table. Nothing is cleaned here. Each row carries:

| Column | Meaning |
|---|---|
| `_ekos_loaded_at` | when the row was loaded |
| `_ekos_run_id` | the run that loaded it |
| `_ekos_source_lsn` | source position at load time |
| `_ekos_op` | `delete` for a key-set-diff tombstone |

Iceberg maintenance (snapshot expiry, compaction, orphan files) runs on `0 3 * * *`.

## Tables

| Bronze table | Source | Mode | Watermark | Not exact | Not compared | Health |
|---|---|---|---|---|---|---|
| `bronze_public.actor` | [public.actor](public.actor) | full |  |  |  | ✅ healthy |
| `bronze_public.address` | [public.address](public.address) | full |  |  |  | ✅ healthy |
| `bronze_public.category` | [public.category](public.category) | full |  |  |  | ✅ healthy |
| `bronze_public.city` | [public.city](public.city) | full |  |  |  | ✅ healthy |
| `bronze_public.country` | [public.country](public.country) | full |  |  |  | ✅ healthy |
| `bronze_public.customer` | [public.customer](public.customer) | incremental | `last_update` |  |  | ✅ healthy |
| `bronze_public.film` | [public.film](public.film) | incremental | `last_update` | rental_duration (widening), length (widening), fulltext (as_text) | special_features | ✅ healthy |
| `bronze_public.film_actor` | [public.film_actor](public.film_actor) | full |  |  |  | ✅ healthy |
| `bronze_public.film_category` | [public.film_category](public.film_category) | full |  |  |  | ✅ healthy |
| `bronze_public.film_embedding` | [public.film_embedding](public.film_embedding) | full |  |  | embedding | ✅ healthy |
| `bronze_public.inventory` | [public.inventory](public.inventory) | incremental | `last_update` |  |  | ✅ healthy |
| `bronze_public.language` | [public.language](public.language) | full |  |  |  | ✅ healthy |
| `bronze_public.payment` | [public.payment](public.payment) | full |  |  |  | ✅ healthy |
| `bronze_public.rental` | [public.rental](public.rental) | incremental | `last_update` |  |  | ✅ healthy |
| `bronze_public.staff` | [public.staff](public.staff) | full |  |  |  | ✅ healthy |
| `bronze_public.store` | [public.store](public.store) | full |  |  |  | ✅ healthy |

## Type mapping

Every PostgreSQL type maps to an Iceberg type with a lossiness class: `exact`, `widening`, `as_text`, `narrowing_safe` or `refused`.

| PostgreSQL | Iceberg (Trino) | Lossiness | Rule | Columns |
|---|---|---|---|---|
| `boolean` | `boolean` | exact | same | 2 |
| `bytea` | `varbinary` | exact | same | 1 |
| `date` | `date` | exact | same | 1 |
| `integer` | `integer` | exact | same | 37 |
| `mpaa_rating` | `varchar` | exact | enum-label | 1 |
| `numeric(4,2)` | `decimal(4,2)` | exact | same | 2 |
| `numeric(5,2)` | `decimal(5,2)` | exact | same | 2 |
| `smallint` | `integer` | widening | int-widen | 2 |
| `text` | `varchar` | exact | varchar | 22 |
| `text[]` | `array(varchar)` | exact | array | 1 |
| `timestamp with time zone` | `timestamp(6) with time zone` | exact | timestamptz | 18 |
| `tsvector` | `varchar` | as_text | as-text | 1 |
| `uuid` | `uuid` | exact | same | 3 |
| `vector(20)` | `array(real)` | exact | pgvector | 1 |
| `year` | `integer` | exact | domain-base | 1 |
