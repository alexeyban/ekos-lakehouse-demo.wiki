<!-- ekos-docs:managed -->
# public.film

_Business meaning of this table, known quirks, data owner._

## Columns

| # | Column | Type | Null | Default | Key | References | Allowed values | PII candidate | Comment |
|---|---|---|---|---|---|---|---|---|---|
| 1 | `film_id` | `integer` | NOT NULL | yes | PK |  |  |  |  |
| 2 | `title` | `text` | NOT NULL |  |  |  |  |  |  |
| 3 | `description` | `text` | null |  |  |  |  |  |  |
| 4 | `release_year` | `year` | null |  |  |  |  |  |  |
| 5 | `language_id` | `integer` | NOT NULL |  |  | [public.language.language_id](public.language) |  |  |  |
| 6 | `original_language_id` | `integer` | null |  |  | [public.language.language_id](public.language) |  |  |  |
| 7 | `rental_duration` | `smallint` | NOT NULL | yes |  |  |  |  |  |
| 8 | `rental_rate` | `numeric(4,2)` | NOT NULL | yes |  |  |  |  |  |
| 9 | `length` | `smallint` | null |  |  |  |  |  |  |
| 10 | `replacement_cost` | `numeric(5,2)` | NOT NULL | yes |  |  |  |  |  |
| 11 | `rating` | `mpaa_rating` | null | yes |  |  | G, PG, PG-13, R, NC-17 |  |  |
| 12 | `last_update` | `timestamp with time zone` | NOT NULL | yes |  |  |  |  |  |
| 13 | `special_features` | `text[]` | null |  |  |  |  |  |  |
| 14 | `fulltext` | `tsvector` | NOT NULL |  |  |  |  |  |  |
| 15 | `length_hours` | `numeric(4,2)` | null | yes |  |  |  |  |  |

## Relations

| Direction | Table | Columns | Constraint |
|---|---|---|---|
| → references | [public.language](public.language) | language_id → language_id | film_language_id_fkey |
| → references | [public.language](public.language) | original_language_id → language_id | film_original_language_id_fkey |
| ← referenced by | [public.film_actor](public.film_actor) | film_id → film_id | film_actor_film_id_fkey |
| ← referenced by | [public.film_category](public.film_category) | film_id → film_id | film_category_film_id_fkey |
| ← referenced by | [public.film_embedding](public.film_embedding) | film_id → film_id | film_embedding_film_id_fkey |
| ← referenced by | [public.inventory](public.inventory) | film_id → film_id | inventory_film_id_fkey |

```mermaid
erDiagram
  public_film {
    integer film_id PK
    text title
    text description
    year release_year
    integer language_id FK
    integer original_language_id FK
    smallint rental_duration
    numeric rental_rate
    smallint length
    numeric replacement_cost
    mpaa_rating rating
    timestamp_with_time_zone last_update
    text special_features
    tsvector fulltext
    numeric length_hours
  }
  public_language {
    integer language_id PK
  }
  public_film_actor {
    integer actor_id PK,FK
    integer film_id PK,FK
  }
  public_film_category {
    integer film_id PK,FK
    integer category_id PK,FK
  }
  public_film_embedding {
    integer film_id PK,FK
  }
  public_inventory {
    integer inventory_id PK
    integer film_id FK
    integer store_id FK
  }
  public_film }o--|| public_language : "language_id"
  public_film }o--o| public_language : "original_language_id"
  public_film_actor }o--|| public_film : "film_id"
  public_film_category }o--|| public_film : "film_id"
  public_film_embedding }o--|| public_film : "film_id"
  public_inventory }o--|| public_film : "film_id"
```

## Load into bronze

|  |  |
|---|---|
| Bronze table | `bronze_public.film` |
| Mode | incremental on watermark `last_update` |
| Hard deletes | key-set diff (tombstones) |
| Evidence | last_update declared as the watermark in settings<br>trigger last_updated runs last_updated() before every update and assigns NEW.last_update<br>last_updated() body sha256 df2a5d93f0f45c50<br>primary key (film_id) allows a key-set diff for deletes |
| Notes |  |

Last reconciliation: **✅ green** — control fired. [Details](Reconciliation-results)

## Downstream

Silver model: [public__film](public__film) · read by [gold__film_catalog_by_rating](film_catalog_by_rating), [gold__inventory_by_store_rating](inventory_by_store_rating), [gold__rentals_by_film_rating_month](rentals_by_film_rating_month)

| Column | Silver | Gold | Other models |
|---|---|---|---|
| `film_id` | `public__film.film_id` | `gold__film_catalog_by_rating.films` |  |
| `title` | `public__film.title` |  |  |
| `description` | `public__film.description` |  |  |
| `release_year` | `public__film.release_year` |  |  |
| `language_id` | `public__film.language_id` |  |  |
| `original_language_id` | `public__film.original_language_id` |  |  |
| `rental_duration` | `public__film.rental_duration` |  |  |
| `rental_rate` | `public__film.rental_rate` | `gold__film_catalog_by_rating.average_rental_rate` |  |
| `length` | `public__film.length` | `gold__film_catalog_by_rating.average_length` |  |
| `replacement_cost` | `public__film.replacement_cost` | `gold__film_catalog_by_rating.total_replacement_cost` |  |
| `rating` | `public__film.rating` | `gold__film_catalog_by_rating.rating`, `gold__inventory_by_store_rating.rating`, `gold__rentals_by_film_rating_month.rating` |  |
| `last_update` | `public__film.last_update` |  |  |
| `special_features` | `public__film.special_features` |  |  |
| `fulltext` | `public__film.fulltext` |  |  |
| `length_hours` | `public__film.length_hours` |  |  |
