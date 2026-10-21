<!-- ekos-docs:managed -->
# public.film_category

_Business meaning of this table, known quirks, data owner._

## Columns

| # | Column | Type | Null | Default | Key | References | Allowed values | PII candidate | Comment |
|---|---|---|---|---|---|---|---|---|---|
| 1 | `film_id` | `integer` | NOT NULL |  | PK | [public.film.film_id](public.film) |  |  |  |
| 2 | `category_id` | `integer` | NOT NULL |  | PK | [public.category.category_id](public.category) |  |  |  |
| 3 | `last_update` | `timestamp with time zone` | NOT NULL | yes |  |  |  |  |  |

## Relations

| Direction | Table | Columns | Constraint |
|---|---|---|---|
| → references | [public.category](public.category) | category_id → category_id | film_category_category_id_fkey |
| → references | [public.film](public.film) | film_id → film_id | film_category_film_id_fkey |

```mermaid
erDiagram
  public_film_category {
    integer film_id PK,FK
    integer category_id PK,FK
    timestamp_with_time_zone last_update
  }
  public_category {
    integer category_id PK
  }
  public_film {
    integer film_id PK
    integer language_id FK
    integer original_language_id FK
  }
  public_film_category }o--|| public_category : "category_id"
  public_film_category }o--|| public_film : "film_id"
```

## Load into bronze

|  |  |
|---|---|
| Bronze table | `bronze_public.film_category` |
| Mode | full |
| Hard deletes | replaced with the table |
| Evidence | about 2367 rows |
| Notes |  |

Last reconciliation: **✅ green** — control fired. [Details](Reconciliation-results)

## Downstream

Silver model: [public__film_category](public__film_category)

| Column | Silver | Gold | Other models |
|---|---|---|---|
| `film_id` | `public__film_category.film_id` |  |  |
| `category_id` | `public__film_category.category_id` |  |  |
| `last_update` | `public__film_category.last_update` |  |  |
