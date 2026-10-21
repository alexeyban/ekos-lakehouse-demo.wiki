<!-- ekos-docs:managed -->
# Business description

## Purpose

_Why this data product exists: the decisions it supports and for whom._

## Scope

_What is in scope._

**Out of scope:** _What is deliberately not covered._

## Source system

Pagila, the DVD-rental sample database for PostgreSQL, loaded into the sandbox's lh-postgres by deploy/fixtures/pagila.sh (pinned to commit 9baf49c, checked by SHA-256). Used here as the demo source; it is not a production system.

The pipeline reads **16 tables** from PostgreSQL 18 (Pagila) (Trino catalog `pagila`).

## Owners and stakeholders

_Data owner, data steward, technical owner, approvers of gold marts (stakeholder + data engineer, RFC 0195)._

## Consumers

_Reports, dashboards, applications and teams that read the gold marts._

## Business questions answered (gold marts)

| Mart | Question | Grain | Status |
|---|---|---|---|
| [film_catalog_by_rating](film_catalog_by_rating) | The film catalogue per rating: how many films, their average rental rate and length, and what replacing every film would cost. | rating | built |
| [inventory_by_store_rating](inventory_by_store_rating) | Copies in stock and distinct film titles per store and film rating. | store, rating | built |
| [rentals_by_film_rating_month](rentals_by_film_rating_month) | Rentals and distinct renting customers per film rating per month. | rating, month | built |
| [rentals_by_store_month](rentals_by_store_month) | Rental count per store per month. | store, month | built |

### KPI definitions

| KPI | Mart | Definition (as written by the stakeholder) |
|---|---|---|
| `films` | film_catalog_by_rating | count of film.film_id |
| `average_rental_rate` | film_catalog_by_rating | average of film.rental_rate |
| `average_length` | film_catalog_by_rating | average of film.length |
| `total_replacement_cost` | film_catalog_by_rating | sum of film.replacement_cost |
| `copies` | inventory_by_store_rating | count of inventory.inventory_id |
| `titles` | inventory_by_store_rating | count distinct inventory.film_id |
| `rentals` | rentals_by_film_rating_month | count of rental.rental_id |
| `customers` | rentals_by_film_rating_month | count distinct rental.customer_id |
| `rentals` | rentals_by_store_month | count of rental.rental_id |
