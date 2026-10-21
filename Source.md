<!-- ekos-docs:managed -->
# Source

Source: **PostgreSQL 18 (Pagila)**, read through Trino catalog `pagila`. [ER diagram](Source-ER-diagram) · [Column lineage](Column-lineage-(STTM))

Pagila, the DVD-rental sample database for PostgreSQL, loaded into the sandbox's lh-postgres by deploy/fixtures/pagila.sh (pinned to commit 9baf49c, checked by SHA-256). Used here as the demo source; it is not a production system.

## Tables

| Table | Columns | Primary key | FKs out | Referenced by | Load | PII candidates | Description |
|---|---|---|---|---|---|---|---|
| [public.actor](public.actor) | 4 | actor_id | 0 | 1 | full | first_name, last_name |  |
| [public.address](public.address) | 8 | address_id | 1 | 3 | full | address_id, address, address2, postal_code, phone |  |
| [public.category](public.category) | 3 | category_id | 0 | 1 | full |  |  |
| [public.city](public.city) | 4 | city_id | 1 | 1 | full |  |  |
| [public.country](public.country) | 3 | country_id | 0 | 1 | full |  |  |
| [public.customer](public.customer) | 12 | customer_id | 2 | 1 | incremental | first_name, last_name, email, address_id |  |
| [public.film](public.film) | 15 | film_id | 2 | 4 | incremental |  |  |
| [public.film_actor](public.film_actor) | 3 | actor_id, film_id | 2 | 0 | full |  |  |
| [public.film_category](public.film_category) | 3 | film_id, category_id | 2 | 0 | full |  |  |
| [public.film_embedding](public.film_embedding) | 3 | film_id | 1 | 0 | full |  |  |
| [public.inventory](public.inventory) | 4 | inventory_id | 2 | 1 | incremental |  |  |
| [public.language](public.language) | 3 | language_id | 0 | 2 | full |  |  |
| [public.payment](public.payment) | 7 | payment_date, payment_id | 0 | 0 | full |  |  |
| [public.rental](public.rental) | 8 | rental_id | 3 | 0 | incremental |  |  |
| [public.staff](public.staff) | 11 | staff_id | 2 | 1 | full | first_name, last_name, address_id, email, password |  |
| [public.store](public.store) | 4 | store_id | 1 | 3 | full | address_id |  |

## Refused tables

_None: every source table has a faithful landing._
