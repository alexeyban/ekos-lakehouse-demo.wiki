<!-- ekos-docs:managed -->
# Column lineage (STTM)

Source-to-target mapping (STTM): one row per source column, through bronze and silver, with every gold column it reaches.

## [public.actor](public.actor)

| Source column | Source type | Bronze type | Bronze mapping | Silver column | Silver transform | Gold columns |
|---|---|---|---|---|---|---|
| `actor_id` | `integer` | `integer` | pass-through | `public__actor.actor_id` | pass-through |  |
| `first_name` | `text` | `varchar` | pass-through | `public__actor.first_name` | pass-through |  |
| `last_name` | `text` | `varchar` | pass-through | `public__actor.last_name` | pass-through |  |
| `last_update` | `timestamp with time zone` | `timestamp(6) with time zone` | `CAST("last_update" AS timestamp(6) with time zone)` | `public__actor.last_update` | pass-through |  |

## [public.address](public.address)

| Source column | Source type | Bronze type | Bronze mapping | Silver column | Silver transform | Gold columns |
|---|---|---|---|---|---|---|
| `address_id` | `integer` | `integer` | pass-through | `public__address.address_id` | pass-through |  |
| `address` | `text` | `varchar` | pass-through | `public__address.address` | pass-through |  |
| `address2` | `text` | `varchar` | pass-through | `public__address.address2` | pass-through |  |
| `district` | `text` | `varchar` | pass-through | `public__address.district` | pass-through |  |
| `city_id` | `integer` | `integer` | pass-through | `public__address.city_id` | pass-through |  |
| `postal_code` | `text` | `varchar` | pass-through | `public__address.postal_code` | pass-through |  |
| `phone` | `text` | `varchar` | pass-through | `public__address.phone` | pass-through |  |
| `last_update` | `timestamp with time zone` | `timestamp(6) with time zone` | `CAST("last_update" AS timestamp(6) with time zone)` | `public__address.last_update` | pass-through |  |

## [public.category](public.category)

| Source column | Source type | Bronze type | Bronze mapping | Silver column | Silver transform | Gold columns |
|---|---|---|---|---|---|---|
| `category_id` | `integer` | `integer` | pass-through | `public__category.category_id` | pass-through |  |
| `name` | `text` | `varchar` | pass-through | `public__category.name` | pass-through |  |
| `last_update` | `timestamp with time zone` | `timestamp(6) with time zone` | `CAST("last_update" AS timestamp(6) with time zone)` | `public__category.last_update` | pass-through |  |

## [public.city](public.city)

| Source column | Source type | Bronze type | Bronze mapping | Silver column | Silver transform | Gold columns |
|---|---|---|---|---|---|---|
| `city_id` | `integer` | `integer` | pass-through | `public__city.city_id` | pass-through |  |
| `city` | `text` | `varchar` | pass-through | `public__city.city` | pass-through |  |
| `country_id` | `integer` | `integer` | pass-through | `public__city.country_id` | pass-through |  |
| `last_update` | `timestamp with time zone` | `timestamp(6) with time zone` | `CAST("last_update" AS timestamp(6) with time zone)` | `public__city.last_update` | pass-through |  |

## [public.country](public.country)

| Source column | Source type | Bronze type | Bronze mapping | Silver column | Silver transform | Gold columns |
|---|---|---|---|---|---|---|
| `country_id` | `integer` | `integer` | pass-through | `public__country.country_id` | pass-through |  |
| `country` | `text` | `varchar` | pass-through | `public__country.country` | pass-through |  |
| `last_update` | `timestamp with time zone` | `timestamp(6) with time zone` | `CAST("last_update" AS timestamp(6) with time zone)` | `public__country.last_update` | pass-through |  |

## [public.customer](public.customer)

| Source column | Source type | Bronze type | Bronze mapping | Silver column | Silver transform | Gold columns |
|---|---|---|---|---|---|---|
| `customer_id` | `integer` | `integer` | pass-through | `public__customer.customer_id` | pass-through |  |
| `store_id` | `integer` | `integer` | pass-through | `public__customer.store_id` | pass-through |  |
| `first_name` | `text` | `varchar` | pass-through | `public__customer.first_name` | pass-through |  |
| `last_name` | `text` | `varchar` | pass-through | `public__customer.last_name` | pass-through |  |
| `email` | `text` | `varchar` | pass-through | `public__customer.email` | pass-through |  |
| `address_id` | `integer` | `integer` | pass-through | `public__customer.address_id` | pass-through |  |
| `activebool` | `boolean` | `boolean` | pass-through | `public__customer.activebool` | pass-through |  |
| `create_date` | `date` | `date` | pass-through | `public__customer.create_date` | pass-through |  |
| `last_update` | `timestamp with time zone` | `timestamp(6) with time zone` | `CAST("last_update" AS timestamp(6) with time zone)` | `public__customer.last_update` | pass-through |  |
| `active` | `integer` | `integer` | pass-through | `public__customer.active` | pass-through |  |
| `uuid` | `uuid` | `uuid` | pass-through | `public__customer.uuid` | pass-through |  |
| `loyalty_tier` | `text` | `varchar` | pass-through | `public__customer.loyalty_tier` | pass-through |  |

## [public.film](public.film)

| Source column | Source type | Bronze type | Bronze mapping | Silver column | Silver transform | Gold columns |
|---|---|---|---|---|---|---|
| `film_id` | `integer` | `integer` | pass-through | `public__film.film_id` | pass-through | `gold__film_catalog_by_rating.films` |
| `title` | `text` | `varchar` | pass-through | `public__film.title` | pass-through |  |
| `description` | `text` | `varchar` | pass-through | `public__film.description` | pass-through |  |
| `release_year` | `year` | `integer` | `CAST("release_year" AS integer)` | `public__film.release_year` | pass-through |  |
| `language_id` | `integer` | `integer` | pass-through | `public__film.language_id` | pass-through |  |
| `original_language_id` | `integer` | `integer` | pass-through | `public__film.original_language_id` | pass-through |  |
| `rental_duration` | `smallint` | `integer` | `CAST("rental_duration" AS integer)` [widening] | `public__film.rental_duration` | pass-through |  |
| `rental_rate` | `numeric(4,2)` | `decimal(4,2)` | pass-through | `public__film.rental_rate` | pass-through | `gold__film_catalog_by_rating.average_rental_rate` |
| `length` | `smallint` | `integer` | `CAST("length" AS integer)` [widening] | `public__film.length` | pass-through | `gold__film_catalog_by_rating.average_length` |
| `replacement_cost` | `numeric(5,2)` | `decimal(5,2)` | pass-through | `public__film.replacement_cost` | pass-through | `gold__film_catalog_by_rating.total_replacement_cost` |
| `rating` | `mpaa_rating` | `varchar` | pass-through | `public__film.rating` | pass-through | `gold__film_catalog_by_rating.rating`<br>`gold__inventory_by_store_rating.rating`<br>`gold__rentals_by_film_rating_month.rating` |
| `last_update` | `timestamp with time zone` | `timestamp(6) with time zone` | `CAST("last_update" AS timestamp(6) with time zone)` | `public__film.last_update` | pass-through |  |
| `special_features` | `text[]` | `array(varchar)` | `CAST("special_features" AS array(varchar))` | `public__film.special_features` | pass-through |  |
| `fulltext` | `tsvector` | `varchar` | pass-through [as_text] | `public__film.fulltext` | pass-through |  |
| `length_hours` | `numeric(4,2)` | `decimal(4,2)` | pass-through | `public__film.length_hours` | pass-through |  |

## [public.film_actor](public.film_actor)

| Source column | Source type | Bronze type | Bronze mapping | Silver column | Silver transform | Gold columns |
|---|---|---|---|---|---|---|
| `actor_id` | `integer` | `integer` | pass-through | `public__film_actor.actor_id` | pass-through |  |
| `film_id` | `integer` | `integer` | pass-through | `public__film_actor.film_id` | pass-through |  |
| `last_update` | `timestamp with time zone` | `timestamp(6) with time zone` | `CAST("last_update" AS timestamp(6) with time zone)` | `public__film_actor.last_update` | pass-through |  |

## [public.film_category](public.film_category)

| Source column | Source type | Bronze type | Bronze mapping | Silver column | Silver transform | Gold columns |
|---|---|---|---|---|---|---|
| `film_id` | `integer` | `integer` | pass-through | `public__film_category.film_id` | pass-through |  |
| `category_id` | `integer` | `integer` | pass-through | `public__film_category.category_id` | pass-through |  |
| `last_update` | `timestamp with time zone` | `timestamp(6) with time zone` | `CAST("last_update" AS timestamp(6) with time zone)` | `public__film_category.last_update` | pass-through |  |

## [public.film_embedding](public.film_embedding)

| Source column | Source type | Bronze type | Bronze mapping | Silver column | Silver transform | Gold columns |
|---|---|---|---|---|---|---|
| `film_id` | `integer` | `integer` | pass-through | `public__film_embedding.film_id` | pass-through |  |
| `embedding` | `vector(20)` | `array(real)` | pass-through | `public__film_embedding.embedding` | pass-through |  |
| `last_update` | `timestamp with time zone` | `timestamp(6) with time zone` | `CAST("last_update" AS timestamp(6) with time zone)` | `public__film_embedding.last_update` | pass-through |  |

## [public.inventory](public.inventory)

| Source column | Source type | Bronze type | Bronze mapping | Silver column | Silver transform | Gold columns |
|---|---|---|---|---|---|---|
| `inventory_id` | `integer` | `integer` | pass-through | `public__inventory.inventory_id` | pass-through | `gold__inventory_by_store_rating.copies` |
| `film_id` | `integer` | `integer` | pass-through | `public__inventory.film_id` | pass-through | `gold__inventory_by_store_rating.titles` |
| `store_id` | `integer` | `integer` | pass-through | `public__inventory.store_id` | pass-through | `gold__inventory_by_store_rating.store`<br>`gold__rentals_by_store_month.store` |
| `last_update` | `timestamp with time zone` | `timestamp(6) with time zone` | `CAST("last_update" AS timestamp(6) with time zone)` | `public__inventory.last_update` | pass-through |  |

## [public.language](public.language)

| Source column | Source type | Bronze type | Bronze mapping | Silver column | Silver transform | Gold columns |
|---|---|---|---|---|---|---|
| `language_id` | `integer` | `integer` | pass-through | `public__language.language_id` | pass-through |  |
| `name` | `text` | `varchar` | pass-through | `public__language.name` | pass-through |  |
| `last_update` | `timestamp with time zone` | `timestamp(6) with time zone` | `CAST("last_update" AS timestamp(6) with time zone)` | `public__language.last_update` | pass-through |  |

## [public.payment](public.payment)

| Source column | Source type | Bronze type | Bronze mapping | Silver column | Silver transform | Gold columns |
|---|---|---|---|---|---|---|
| `payment_id` | `integer` | `integer` | pass-through | `public__payment.payment_id` | pass-through |  |
| `customer_id` | `integer` | `integer` | pass-through | `public__payment.customer_id` | pass-through |  |
| `staff_id` | `integer` | `integer` | pass-through | `public__payment.staff_id` | pass-through |  |
| `rental_id` | `integer` | `integer` | pass-through | `public__payment.rental_id` | pass-through |  |
| `amount` | `numeric(5,2)` | `decimal(5,2)` | pass-through | `public__payment.amount` | pass-through |  |
| `payment_date` | `timestamp with time zone` | `timestamp(6) with time zone` | `CAST("payment_date" AS timestamp(6) with time zone)` | `public__payment.payment_date` | pass-through |  |
| `uuid` | `uuid` | `uuid` | pass-through | `public__payment.uuid` | pass-through |  |

## [public.rental](public.rental)

| Source column | Source type | Bronze type | Bronze mapping | Silver column | Silver transform | Gold columns |
|---|---|---|---|---|---|---|
| `rental_id` | `integer` | `integer` | pass-through | `public__rental.rental_id` | pass-through | `gold__rentals_by_film_rating_month.rentals`<br>`gold__rentals_by_store_month.rentals` |
| `rented_at` | `timestamp with time zone` | `timestamp(6) with time zone` | `CAST("rented_at" AS timestamp(6) with time zone)` | `public__rental.rented_at` | pass-through | `gold__rentals_by_film_rating_month.month`<br>`gold__rentals_by_store_month.month` |
| `inventory_id` | `integer` | `integer` | pass-through | `public__rental.inventory_id` | pass-through |  |
| `customer_id` | `integer` | `integer` | pass-through | `public__rental.customer_id` | pass-through | `gold__rentals_by_film_rating_month.customers` |
| `return_date` | `timestamp with time zone` | `timestamp(6) with time zone` | `CAST("return_date" AS timestamp(6) with time zone)` | `public__rental.return_date` | pass-through |  |
| `staff_id` | `integer` | `integer` | pass-through | `public__rental.staff_id` | pass-through |  |
| `last_update` | `timestamp with time zone` | `timestamp(6) with time zone` | `CAST("last_update" AS timestamp(6) with time zone)` | `public__rental.last_update` | pass-through |  |
| `uuid` | `uuid` | `uuid` | pass-through | `public__rental.uuid` | pass-through |  |

## [public.staff](public.staff)

| Source column | Source type | Bronze type | Bronze mapping | Silver column | Silver transform | Gold columns |
|---|---|---|---|---|---|---|
| `staff_id` | `integer` | `integer` | pass-through | `public__staff.staff_id` | pass-through |  |
| `first_name` | `text` | `varchar` | pass-through | `public__staff.first_name` | pass-through |  |
| `last_name` | `text` | `varchar` | pass-through | `public__staff.last_name` | pass-through |  |
| `address_id` | `integer` | `integer` | pass-through | `public__staff.address_id` | pass-through |  |
| `email` | `text` | `varchar` | pass-through | `public__staff.email` | pass-through |  |
| `store_id` | `integer` | `integer` | pass-through | `public__staff.store_id` | pass-through |  |
| `active` | `boolean` | `boolean` | pass-through | `public__staff.active` | pass-through |  |
| `username` | `text` | `varchar` | pass-through | `public__staff.username` | pass-through |  |
| `password` | `text` | `varchar` | pass-through | `public__staff.password` | pass-through |  |
| `last_update` | `timestamp with time zone` | `timestamp(6) with time zone` | `CAST("last_update" AS timestamp(6) with time zone)` | `public__staff.last_update` | pass-through |  |
| `picture` | `bytea` | `varbinary` | pass-through | `public__staff.picture` | pass-through |  |

## [public.store](public.store)

| Source column | Source type | Bronze type | Bronze mapping | Silver column | Silver transform | Gold columns |
|---|---|---|---|---|---|---|
| `store_id` | `integer` | `integer` | pass-through | `public__store.store_id` | pass-through |  |
| `manager_staff_id` | `integer` | `integer` | pass-through | `public__store.manager_staff_id` | pass-through |  |
| `address_id` | `integer` | `integer` | pass-through | `public__store.address_id` | pass-through |  |
| `last_update` | `timestamp with time zone` | `timestamp(6) with time zone` | `CAST("last_update" AS timestamp(6) with time zone)` | `public__store.last_update` | pass-through |  |

## Gold columns back to source

| Gold column | Source column | Transform chain (bronze → silver → gold) |
|---|---|---|
| `gold__film_catalog_by_rating.rating` | `public.film.rating` | pass-through → pass-through → pass-through |
| `gold__film_catalog_by_rating.films` | `public.film.film_id` | pass-through → pass-through → COUNT("film"."film_id") |
| `gold__film_catalog_by_rating.average_rental_rate` | `public.film.rental_rate` | pass-through → pass-through → AVG("film"."rental_rate") |
| `gold__film_catalog_by_rating.average_length` | `public.film.length` | CAST("length" AS integer) [widening] → pass-through → AVG("film"."length") |
| `gold__film_catalog_by_rating.total_replacement_cost` | `public.film.replacement_cost` | pass-through → pass-through → SUM("film"."replacement_cost") |
| `gold__inventory_by_store_rating.store` | `public.inventory.store_id` | pass-through → pass-through → "inventory"."store_id" |
| `gold__inventory_by_store_rating.rating` | `public.film.rating` | pass-through → pass-through → pass-through |
| `gold__inventory_by_store_rating.copies` | `public.inventory.inventory_id` | pass-through → pass-through → COUNT("inventory"."inventory_id") |
| `gold__inventory_by_store_rating.titles` | `public.inventory.film_id` | pass-through → pass-through → COUNT(DISTINCT "inventory"."film_id") |
| `gold__rentals_by_film_rating_month.rating` | `public.film.rating` | pass-through → pass-through → pass-through |
| `gold__rentals_by_film_rating_month.month` | `public.rental.rented_at` | CAST("rented_at" AS timestamp(6) with time zone) → pass-through → DATE_TRUNC('MONTH', "rental"."rented_at") |
| `gold__rentals_by_film_rating_month.rentals` | `public.rental.rental_id` | pass-through → pass-through → COUNT("rental"."rental_id") |
| `gold__rentals_by_film_rating_month.customers` | `public.rental.customer_id` | pass-through → pass-through → COUNT(DISTINCT "rental"."customer_id") |
| `gold__rentals_by_store_month.store` | `public.inventory.store_id` | pass-through → pass-through → "inventory"."store_id" |
| `gold__rentals_by_store_month.month` | `public.rental.rented_at` | CAST("rented_at" AS timestamp(6) with time zone) → pass-through → DATE_TRUNC('MONTH', "rental"."rented_at") |
| `gold__rentals_by_store_month.rentals` | `public.rental.rental_id` | pass-through → pass-through → COUNT("rental"."rental_id") |
