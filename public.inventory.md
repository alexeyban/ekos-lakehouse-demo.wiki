<!-- ekos-docs:managed -->
# public.inventory

_Business meaning of this table, known quirks, data owner._

## Columns

| # | Column | Type | Null | Default | Key | References | Allowed values | PII candidate | Comment |
|---|---|---|---|---|---|---|---|---|---|
| 1 | `inventory_id` | `integer` | NOT NULL | yes | PK |  |  |  |  |
| 2 | `film_id` | `integer` | NOT NULL |  |  | [public.film.film_id](public.film) |  |  |  |
| 3 | `store_id` | `integer` | NOT NULL |  |  | [public.store.store_id](public.store) |  |  |  |
| 4 | `last_update` | `timestamp with time zone` | NOT NULL | yes |  |  |  |  |  |

## Relations

| Direction | Table | Columns | Constraint |
|---|---|---|---|
| → references | [public.film](public.film) | film_id → film_id | inventory_film_id_fkey |
| → references | [public.store](public.store) | store_id → store_id | inventory_store_id_fkey |
| ← referenced by | [public.rental](public.rental) | inventory_id → inventory_id | rental_inventory_id_fkey |

```mermaid
erDiagram
  public_inventory {
    integer inventory_id PK
    integer film_id FK
    integer store_id FK
    timestamp_with_time_zone last_update
  }
  public_film {
    integer film_id PK
    integer language_id FK
    integer original_language_id FK
  }
  public_store {
    integer store_id PK
    integer address_id FK
  }
  public_rental {
    integer rental_id PK
    integer inventory_id FK
    integer customer_id FK
    integer staff_id FK
  }
  public_inventory }o--|| public_film : "film_id"
  public_inventory }o--|| public_store : "store_id"
  public_rental }o--|| public_inventory : "inventory_id"
```

## Load into bronze

|  |  |
|---|---|
| Bronze table | `bronze_public.inventory` |
| Mode | incremental on watermark `last_update` |
| Hard deletes | key-set diff (tombstones) |
| Evidence | last_update declared as the watermark in settings<br>trigger last_updated runs last_updated() before every update and assigns NEW.last_update<br>last_updated() body sha256 df2a5d93f0f45c50<br>primary key (inventory_id) allows a key-set diff for deletes |
| Notes |  |

Last reconciliation: **✅ green** — control fired. [Details](Reconciliation-results)

## Downstream

Silver model: [public__inventory](public__inventory) · read by [gold__inventory_by_store_rating](inventory_by_store_rating), [gold__rentals_by_film_rating_month](rentals_by_film_rating_month), [gold__rentals_by_store_month](rentals_by_store_month)

| Column | Silver | Gold | Other models |
|---|---|---|---|
| `inventory_id` | `public__inventory.inventory_id` | `gold__inventory_by_store_rating.copies` |  |
| `film_id` | `public__inventory.film_id` | `gold__inventory_by_store_rating.titles` |  |
| `store_id` | `public__inventory.store_id` | `gold__inventory_by_store_rating.store`, `gold__rentals_by_store_month.store` |  |
| `last_update` | `public__inventory.last_update` |  |  |
