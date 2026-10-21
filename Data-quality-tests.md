<!-- ekos-docs:managed -->
# Data quality tests

> Evidence collected 2026-10-21 16:35 UTC at pipeline commit `c86ac88`.

Every data-quality rule, the fact it comes from and its last result. Rules are generated: a primary key becomes `unique` + `not_null`, a NOT NULL column `not_null`, a declared foreign key `relationships`, an enum `accepted_values`; gold marts get grain uniqueness and measure reconciliation.

## Rule catalogue

| Rule | Tests |
|---|---|
| ekos_unique_combination | 4 |
| enum-labels | 1 |
| foreign-key | 19 |
| not-null | 78 |
| primary-key | 16 |

## Coverage

| Model | Layer | Tests | Key | Not null | Relationships | Documented columns |
|---|---|---|---|---|---|---|
| [gold__film_catalog_by_rating](film_catalog_by_rating) | gold | 1 | ✅ | — | — | 5/5 |
| [gold__inventory_by_store_rating](inventory_by_store_rating) | gold | 1 | ✅ | — | — | 4/4 |
| [gold__rentals_by_film_rating_month](rentals_by_film_rating_month) | gold | 1 | ✅ | — | — | 4/4 |
| [gold__rentals_by_store_month](rentals_by_store_month) | gold | 1 | ✅ | — | — | 3/3 |
| [public__actor](public__actor) | silver | 5 | ✅ | ✅ | — | 0/5 |
| [public__address](public__address) | silver | 8 | ✅ | ✅ | ✅ | 0/9 |
| [public__category](public__category) | silver | 4 | ✅ | ✅ | — | 0/4 |
| [public__city](public__city) | silver | 6 | ✅ | ✅ | ✅ | 0/5 |
| [public__country](public__country) | silver | 4 | ✅ | ✅ | — | 0/4 |
| [public__customer](public__customer) | silver | 11 | ✅ | ✅ | ✅ | 0/13 |
| [public__film](public__film) | silver | 12 | ✅ | ✅ | ✅ | 0/16 |
| [public__film_actor](public__film_actor) | silver | 6 | ✅ | ✅ | ✅ | 0/4 |
| [public__film_category](public__film_category) | silver | 6 | ✅ | ✅ | ✅ | 0/4 |
| [public__film_embedding](public__film_embedding) | silver | 5 | ✅ | ✅ | ✅ | 0/4 |
| [public__inventory](public__inventory) | silver | 7 | ✅ | ✅ | ✅ | 0/5 |
| [public__language](public__language) | silver | 4 | ✅ | ✅ | — | 0/4 |
| [public__payment](public__payment) | silver | 8 | ✅ | ✅ | — | 0/8 |
| [public__rental](public__rental) | silver | 11 | ✅ | ✅ | ✅ | 0/9 |
| [public__staff](public__staff) | silver | 11 | ✅ | ✅ | ✅ | 0/12 |
| [public__store](public__store) | silver | 6 | ✅ | ✅ | ✅ | 0/5 |
