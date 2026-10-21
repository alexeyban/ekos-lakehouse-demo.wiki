<!-- ekos-docs:managed -->
# Lineage

Table-level lineage from the source through bronze and silver to gold. Column-level lineage is on [Column lineage (source-to-target mapping)](Column-lineage-(STTM)) and on every table page.

```mermaid
flowchart LR
  subgraph L_source["Source"]
    source_public_actor[("public.actor")]
    source_public_address[("public.address")]
    source_public_category[("public.category")]
    source_public_city[("public.city")]
    source_public_country[("public.country")]
    source_public_customer[("public.customer")]
    source_public_film[("public.film")]
    source_public_film_actor[("public.film_actor")]
    source_public_film_category[("public.film_category")]
    source_public_film_embedding[("public.film_embedding")]
    source_public_inventory[("public.inventory")]
    source_public_language[("public.language")]
    source_public_payment[("public.payment")]
    source_public_rental[("public.rental")]
    source_public_staff[("public.staff")]
    source_public_store[("public.store")]
  end
  subgraph L_bronze["Bronze"]
    bronze_bronze_public_actor["bronze_public.actor"]
    bronze_bronze_public_address["bronze_public.address"]
    bronze_bronze_public_category["bronze_public.category"]
    bronze_bronze_public_city["bronze_public.city"]
    bronze_bronze_public_country["bronze_public.country"]
    bronze_bronze_public_customer["bronze_public.customer"]
    bronze_bronze_public_film["bronze_public.film"]
    bronze_bronze_public_film_actor["bronze_public.film_actor"]
    bronze_bronze_public_film_category["bronze_public.film_category"]
    bronze_bronze_public_film_embedding["bronze_public.film_embedding"]
    bronze_bronze_public_inventory["bronze_public.inventory"]
    bronze_bronze_public_language["bronze_public.language"]
    bronze_bronze_public_payment["bronze_public.payment"]
    bronze_bronze_public_rental["bronze_public.rental"]
    bronze_bronze_public_staff["bronze_public.staff"]
    bronze_bronze_public_store["bronze_public.store"]
  end
  subgraph L_silver["Silver"]
    silver_public__actor["public__actor"]
    silver_public__address["public__address"]
    silver_public__category["public__category"]
    silver_public__city["public__city"]
    silver_public__country["public__country"]
    silver_public__customer["public__customer"]
    silver_public__film["public__film"]
    silver_public__film_actor["public__film_actor"]
    silver_public__film_category["public__film_category"]
    silver_public__film_embedding["public__film_embedding"]
    silver_public__inventory["public__inventory"]
    silver_public__language["public__language"]
    silver_public__payment["public__payment"]
    silver_public__rental["public__rental"]
    silver_public__staff["public__staff"]
    silver_public__store["public__store"]
  end
  subgraph L_gold["Gold"]
    gold_gold__film_catalog_by_rating[["gold__film_catalog_by_rating"]]
    gold_gold__inventory_by_store_rating[["gold__inventory_by_store_rating"]]
    gold_gold__rentals_by_film_rating_month[["gold__rentals_by_film_rating_month"]]
    gold_gold__rentals_by_store_month[["gold__rentals_by_store_month"]]
  end
  bronze_bronze_public_actor --> silver_public__actor
  bronze_bronze_public_address --> silver_public__address
  bronze_bronze_public_category --> silver_public__category
  bronze_bronze_public_city --> silver_public__city
  bronze_bronze_public_country --> silver_public__country
  bronze_bronze_public_customer --> silver_public__customer
  bronze_bronze_public_film --> silver_public__film
  bronze_bronze_public_film_actor --> silver_public__film_actor
  bronze_bronze_public_film_category --> silver_public__film_category
  bronze_bronze_public_film_embedding --> silver_public__film_embedding
  bronze_bronze_public_inventory --> silver_public__inventory
  bronze_bronze_public_language --> silver_public__language
  bronze_bronze_public_payment --> silver_public__payment
  bronze_bronze_public_rental --> silver_public__rental
  bronze_bronze_public_staff --> silver_public__staff
  bronze_bronze_public_store --> silver_public__store
  silver_public__film --> gold_gold__film_catalog_by_rating
  silver_public__film --> gold_gold__inventory_by_store_rating
  silver_public__film --> gold_gold__rentals_by_film_rating_month
  silver_public__inventory --> gold_gold__inventory_by_store_rating
  silver_public__inventory --> gold_gold__rentals_by_film_rating_month
  silver_public__inventory --> gold_gold__rentals_by_store_month
  silver_public__rental --> gold_gold__rentals_by_film_rating_month
  silver_public__rental --> gold_gold__rentals_by_store_month
  source_public_actor --> bronze_bronze_public_actor
  source_public_address --> bronze_bronze_public_address
  source_public_category --> bronze_bronze_public_category
  source_public_city --> bronze_bronze_public_city
  source_public_country --> bronze_bronze_public_country
  source_public_customer --> bronze_bronze_public_customer
  source_public_film --> bronze_bronze_public_film
  source_public_film_actor --> bronze_bronze_public_film_actor
  source_public_film_category --> bronze_bronze_public_film_category
  source_public_film_embedding --> bronze_bronze_public_film_embedding
  source_public_inventory --> bronze_bronze_public_inventory
  source_public_language --> bronze_bronze_public_language
  source_public_payment --> bronze_bronze_public_payment
  source_public_rental --> bronze_bronze_public_rental
  source_public_staff --> bronze_bronze_public_staff
  source_public_store --> bronze_bronze_public_store
```

| Source | Bronze | Silver | Read by |
|---|---|---|---|
| [public.actor](public.actor) | `bronze_public.actor` | [public__actor](public__actor) |  |
| [public.address](public.address) | `bronze_public.address` | [public__address](public__address) |  |
| [public.category](public.category) | `bronze_public.category` | [public__category](public__category) |  |
| [public.city](public.city) | `bronze_public.city` | [public__city](public__city) |  |
| [public.country](public.country) | `bronze_public.country` | [public__country](public__country) |  |
| [public.customer](public.customer) | `bronze_public.customer` | [public__customer](public__customer) |  |
| [public.film](public.film) | `bronze_public.film` | [public__film](public__film) | [gold__film_catalog_by_rating](film_catalog_by_rating), [gold__inventory_by_store_rating](inventory_by_store_rating), [gold__rentals_by_film_rating_month](rentals_by_film_rating_month) |
| [public.film_actor](public.film_actor) | `bronze_public.film_actor` | [public__film_actor](public__film_actor) |  |
| [public.film_category](public.film_category) | `bronze_public.film_category` | [public__film_category](public__film_category) |  |
| [public.film_embedding](public.film_embedding) | `bronze_public.film_embedding` | [public__film_embedding](public__film_embedding) |  |
| [public.inventory](public.inventory) | `bronze_public.inventory` | [public__inventory](public__inventory) | [gold__inventory_by_store_rating](inventory_by_store_rating), [gold__rentals_by_film_rating_month](rentals_by_film_rating_month), [gold__rentals_by_store_month](rentals_by_store_month) |
| [public.language](public.language) | `bronze_public.language` | [public__language](public__language) |  |
| [public.payment](public.payment) | `bronze_public.payment` | [public__payment](public__payment) |  |
| [public.rental](public.rental) | `bronze_public.rental` | [public__rental](public__rental) | [gold__rentals_by_film_rating_month](rentals_by_film_rating_month), [gold__rentals_by_store_month](rentals_by_store_month) |
| [public.staff](public.staff) | `bronze_public.staff` | [public__staff](public__staff) |  |
| [public.store](public.store) | `bronze_public.store` | [public__store](public__store) |  |

## How lineage is derived

- **source → bronze:** the deployed plan's column mapping (`expr`, lossiness).
- **bronze → silver → gold:** the dbt SQL parsed in Trino's dialect (sqlglot), `select *` expanded with upstream columns.
- Edges marked _by name_ were matched on column names because the SQL did not parse.
