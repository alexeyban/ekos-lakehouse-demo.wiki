<!-- ekos-docs:managed -->
# Data dictionary

Business-facing columns: silver (conformed entities) and gold (marts). Descriptions come from source comments and mart definitions.

## [gold__film_catalog_by_rating](film_catalog_by_rating) (gold)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `rating` | `varchar` | film.rating — column `film.rating` |  | public.film.rating |  |
| `films` | `bigint` | count of film.film_id — count over `film.film_id` |  | public.film.film_id |  |
| `average_rental_rate` | `decimal(4,2)` | average of film.rental_rate — avg over `film.rental_rate` |  | public.film.rental_rate |  |
| `average_length` | `double` | average of film.length — avg over `film.length` |  | public.film.length |  |
| `total_replacement_cost` | `decimal(38,2)` | sum of film.replacement_cost — sum over `film.replacement_cost` |  | public.film.replacement_cost |  |

## [gold__inventory_by_store_rating](inventory_by_store_rating) (gold)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `store` | `integer` | inventory.store_id — column `inventory.store_id` |  | public.inventory.store_id |  |
| `rating` | `varchar` | film.rating — column `film.rating` |  | public.film.rating |  |
| `copies` | `bigint` | count of inventory.inventory_id — count over `inventory.inventory_id` |  | public.inventory.inventory_id |  |
| `titles` | `bigint` | count distinct inventory.film_id — count distinct over `inventory.film_id` |  | public.inventory.film_id |  |

## [gold__rentals_by_film_rating_month](rentals_by_film_rating_month) (gold)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `rating` | `varchar` | film.rating — column `film.rating` |  | public.film.rating |  |
| `month` | `timestamp(6) with time zone` | month of rental.rented_at — `rental.rented_at` truncated to the month |  | public.rental.rented_at |  |
| `rentals` | `bigint` | count of rental.rental_id — count over `rental.rental_id` |  | public.rental.rental_id |  |
| `customers` | `bigint` | count distinct rental.customer_id — count distinct over `rental.customer_id` |  | public.rental.customer_id |  |

## [gold__rentals_by_store_month](rentals_by_store_month) (gold)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `store` | `integer` | inventory.store_id — column `inventory.store_id` |  | public.inventory.store_id |  |
| `month` | `timestamp(6) with time zone` | month of rental.rented_at — `rental.rented_at` truncated to the month |  | public.rental.rented_at |  |
| `rentals` | `bigint` | count of rental.rental_id — count over `rental.rental_id` |  | public.rental.rental_id |  |

## [public__actor](public__actor) (silver)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `actor_id` | `integer` |  | required | public.actor.actor_id |  |
| `first_name` | `varchar` |  | required | public.actor.first_name | personname ⚠️ unmasked |
| `last_name` | `varchar` |  | required | public.actor.last_name | personname ⚠️ unmasked |
| `last_update` | `timestamp(6) with time zone` |  | required | public.actor.last_update |  |
| `_ekos_bronze_loaded_at` | `timestamp(6) with time zone` |  |  |  |  |

## [public__address](public__address) (silver)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `address_id` | `integer` |  | required | public.address.address_id | postaladdress ⚠️ unmasked |
| `address` | `varchar` |  | required | public.address.address | postaladdress ⚠️ unmasked |
| `address2` | `varchar` |  |  | public.address.address2 | postaladdress ⚠️ unmasked |
| `district` | `varchar` |  | required | public.address.district |  |
| `city_id` | `integer` |  | required | public.address.city_id |  |
| `postal_code` | `varchar` |  |  | public.address.postal_code | postaladdress ⚠️ unmasked |
| `phone` | `varchar` |  | required | public.address.phone | phone ⚠️ unmasked |
| `last_update` | `timestamp(6) with time zone` |  | required | public.address.last_update |  |
| `_ekos_bronze_loaded_at` | `timestamp(6) with time zone` |  |  |  |  |

## [public__category](public__category) (silver)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `category_id` | `integer` |  | required | public.category.category_id |  |
| `name` | `varchar` |  | required | public.category.name |  |
| `last_update` | `timestamp(6) with time zone` |  | required | public.category.last_update |  |
| `_ekos_bronze_loaded_at` | `timestamp(6) with time zone` |  |  |  |  |

## [public__city](public__city) (silver)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `city_id` | `integer` |  | required | public.city.city_id |  |
| `city` | `varchar` |  | required | public.city.city |  |
| `country_id` | `integer` |  | required | public.city.country_id |  |
| `last_update` | `timestamp(6) with time zone` |  | required | public.city.last_update |  |
| `_ekos_bronze_loaded_at` | `timestamp(6) with time zone` |  |  |  |  |

## [public__country](public__country) (silver)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `country_id` | `integer` |  | required | public.country.country_id |  |
| `country` | `varchar` |  | required | public.country.country |  |
| `last_update` | `timestamp(6) with time zone` |  | required | public.country.last_update |  |
| `_ekos_bronze_loaded_at` | `timestamp(6) with time zone` |  |  |  |  |

## [public__customer](public__customer) (silver)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `customer_id` | `integer` |  | required | public.customer.customer_id |  |
| `store_id` | `integer` |  | required | public.customer.store_id |  |
| `first_name` | `varchar` |  | required | public.customer.first_name | personname ⚠️ unmasked |
| `last_name` | `varchar` |  | required | public.customer.last_name | personname ⚠️ unmasked |
| `email` | `varchar` |  |  | public.customer.email | email ⚠️ unmasked |
| `address_id` | `integer` |  | required | public.customer.address_id | postaladdress ⚠️ unmasked |
| `activebool` | `boolean` |  | required | public.customer.activebool |  |
| `create_date` | `date` |  | required | public.customer.create_date |  |
| `last_update` | `timestamp(6) with time zone` |  |  | public.customer.last_update |  |
| `active` | `integer` |  |  | public.customer.active |  |
| `uuid` | `uuid` |  | required | public.customer.uuid |  |
| `loyalty_tier` | `varchar` |  |  | public.customer.loyalty_tier |  |
| `_ekos_bronze_loaded_at` | `timestamp(6) with time zone` |  |  |  |  |

## [public__film](public__film) (silver)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `film_id` | `integer` |  | required | public.film.film_id |  |
| `title` | `varchar` |  | required | public.film.title |  |
| `description` | `varchar` |  |  | public.film.description |  |
| `release_year` | `integer` |  |  | public.film.release_year |  |
| `language_id` | `integer` |  | required | public.film.language_id |  |
| `original_language_id` | `integer` |  |  | public.film.original_language_id |  |
| `rental_duration` | `integer` |  | required | public.film.rental_duration |  |
| `rental_rate` | `decimal(4,2)` |  | required | public.film.rental_rate |  |
| `length` | `integer` |  |  | public.film.length |  |
| `replacement_cost` | `decimal(5,2)` |  | required | public.film.replacement_cost |  |
| `rating` | `varchar` |  |  | public.film.rating |  |
| `last_update` | `timestamp(6) with time zone` |  | required | public.film.last_update |  |
| `special_features` | `array(varchar)` |  |  | public.film.special_features |  |
| `fulltext` | `varchar` |  | required | public.film.fulltext |  |
| `length_hours` | `decimal(4,2)` |  |  | public.film.length_hours |  |
| `_ekos_bronze_loaded_at` | `timestamp(6) with time zone` |  |  |  |  |

## [public__film_actor](public__film_actor) (silver)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `actor_id` | `integer` |  | required | public.film_actor.actor_id |  |
| `film_id` | `integer` |  | required | public.film_actor.film_id |  |
| `last_update` | `timestamp(6) with time zone` |  | required | public.film_actor.last_update |  |
| `_ekos_bronze_loaded_at` | `timestamp(6) with time zone` |  |  |  |  |

## [public__film_category](public__film_category) (silver)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `film_id` | `integer` |  | required | public.film_category.film_id |  |
| `category_id` | `integer` |  | required | public.film_category.category_id |  |
| `last_update` | `timestamp(6) with time zone` |  | required | public.film_category.last_update |  |
| `_ekos_bronze_loaded_at` | `timestamp(6) with time zone` |  |  |  |  |

## [public__film_embedding](public__film_embedding) (silver)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `film_id` | `integer` |  | required | public.film_embedding.film_id |  |
| `embedding` | `array(real)` |  | required | public.film_embedding.embedding |  |
| `last_update` | `timestamp(6) with time zone` |  | required | public.film_embedding.last_update |  |
| `_ekos_bronze_loaded_at` | `timestamp(6) with time zone` |  |  |  |  |

## [public__inventory](public__inventory) (silver)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `inventory_id` | `integer` |  | required | public.inventory.inventory_id |  |
| `film_id` | `integer` |  | required | public.inventory.film_id |  |
| `store_id` | `integer` |  | required | public.inventory.store_id |  |
| `last_update` | `timestamp(6) with time zone` |  | required | public.inventory.last_update |  |
| `_ekos_bronze_loaded_at` | `timestamp(6) with time zone` |  |  |  |  |

## [public__language](public__language) (silver)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `language_id` | `integer` |  | required | public.language.language_id |  |
| `name` | `varchar` |  | required | public.language.name |  |
| `last_update` | `timestamp(6) with time zone` |  | required | public.language.last_update |  |
| `_ekos_bronze_loaded_at` | `timestamp(6) with time zone` |  |  |  |  |

## [public__payment](public__payment) (silver)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `payment_id` | `integer` |  | required | public.payment.payment_id |  |
| `customer_id` | `integer` |  | required | public.payment.customer_id |  |
| `staff_id` | `integer` |  | required | public.payment.staff_id |  |
| `rental_id` | `integer` |  | required | public.payment.rental_id |  |
| `amount` | `decimal(5,2)` |  | required | public.payment.amount |  |
| `payment_date` | `timestamp(6) with time zone` |  | required | public.payment.payment_date |  |
| `uuid` | `uuid` |  | required | public.payment.uuid |  |
| `_ekos_bronze_loaded_at` | `timestamp(6) with time zone` |  |  |  |  |

## [public__rental](public__rental) (silver)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `rental_id` | `integer` |  | required | public.rental.rental_id |  |
| `rented_at` | `timestamp(6) with time zone` |  | required | public.rental.rented_at |  |
| `inventory_id` | `integer` |  | required | public.rental.inventory_id |  |
| `customer_id` | `integer` |  | required | public.rental.customer_id |  |
| `return_date` | `timestamp(6) with time zone` |  |  | public.rental.return_date |  |
| `staff_id` | `integer` |  | required | public.rental.staff_id |  |
| `last_update` | `timestamp(6) with time zone` |  | required | public.rental.last_update |  |
| `uuid` | `uuid` |  | required | public.rental.uuid |  |
| `_ekos_bronze_loaded_at` | `timestamp(6) with time zone` |  |  |  |  |

## [public__staff](public__staff) (silver)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `staff_id` | `integer` |  | required | public.staff.staff_id |  |
| `first_name` | `varchar` |  | required | public.staff.first_name | personname ⚠️ unmasked |
| `last_name` | `varchar` |  | required | public.staff.last_name | personname ⚠️ unmasked |
| `address_id` | `integer` |  | required | public.staff.address_id | postaladdress ⚠️ unmasked |
| `email` | `varchar` |  |  | public.staff.email | email ⚠️ unmasked |
| `store_id` | `integer` |  | required | public.staff.store_id |  |
| `active` | `boolean` |  | required | public.staff.active |  |
| `username` | `varchar` |  | required | public.staff.username |  |
| `password` | `varchar` |  |  | public.staff.password | credential ⚠️ unmasked |
| `last_update` | `timestamp(6) with time zone` |  | required | public.staff.last_update |  |
| `picture` | `varbinary` |  |  | public.staff.picture |  |
| `_ekos_bronze_loaded_at` | `timestamp(6) with time zone` |  |  |  |  |

## [public__store](public__store) (silver)

| Column | Type | Description | Nullability | Source | PII |
|---|---|---|---|---|---|
| `store_id` | `integer` |  | required | public.store.store_id |  |
| `manager_staff_id` | `integer` |  | required | public.store.manager_staff_id |  |
| `address_id` | `integer` |  | required | public.store.address_id | postaladdress ⚠️ unmasked |
| `last_update` | `timestamp(6) with time zone` |  | required | public.store.last_update |  |
| `_ekos_bronze_loaded_at` | `timestamp(6) with time zone` |  |  |  |  |
