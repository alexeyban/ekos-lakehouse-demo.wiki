<!-- ekos-docs:managed -->
# Glossary

Business terms, where each is defined and how it is implemented. A term used in a gold mart must resolve to a silver column or a confirmed concept (RFC 0195); unresolved terms are asked back to the author, never guessed.

| Term | Definition | Defined in | Implemented as |
|---|---|---|---|
| **rating** (dimension) | film.rating | mart [film_catalog_by_rating](film_catalog_by_rating) | `column 'film.rating'` |
| **films** (measure) | count of film.film_id | mart [film_catalog_by_rating](film_catalog_by_rating) | `count over 'film.film_id'` |
| **average_rental_rate** (measure) | average of film.rental_rate | mart [film_catalog_by_rating](film_catalog_by_rating) | `avg over 'film.rental_rate'` |
| **average_length** (measure) | average of film.length | mart [film_catalog_by_rating](film_catalog_by_rating) | `avg over 'film.length'` |
| **total_replacement_cost** (measure) | sum of film.replacement_cost | mart [film_catalog_by_rating](film_catalog_by_rating) | `sum over 'film.replacement_cost'` |
| **store** (dimension) | inventory.store_id | mart [inventory_by_store_rating](inventory_by_store_rating) | `column 'inventory.store_id'` |
| **rating** (dimension) | film.rating | mart [inventory_by_store_rating](inventory_by_store_rating) | `column 'film.rating'` |
| **copies** (measure) | count of inventory.inventory_id | mart [inventory_by_store_rating](inventory_by_store_rating) | `count over 'inventory.inventory_id'` |
| **titles** (measure) | count distinct inventory.film_id | mart [inventory_by_store_rating](inventory_by_store_rating) | `count distinct over 'inventory.film_id'` |
| **rating** (dimension) | film.rating | mart [rentals_by_film_rating_month](rentals_by_film_rating_month) | `column 'film.rating'` |
| **month** (dimension) | month of rental.rented_at | mart [rentals_by_film_rating_month](rentals_by_film_rating_month) | `'rental.rented_at' truncated to the month` |
| **rentals** (measure) | count of rental.rental_id | mart [rentals_by_film_rating_month](rentals_by_film_rating_month) | `count over 'rental.rental_id'` |
| **customers** (measure) | count distinct rental.customer_id | mart [rentals_by_film_rating_month](rentals_by_film_rating_month) | `count distinct over 'rental.customer_id'` |
| **store** (dimension) | inventory.store_id | mart [rentals_by_store_month](rentals_by_store_month) | `column 'inventory.store_id'` |
| **month** (dimension) | month of rental.rented_at | mart [rentals_by_store_month](rentals_by_store_month) | `'rental.rented_at' truncated to the month` |
| **rentals** (measure) | count of rental.rental_id | mart [rentals_by_store_month](rentals_by_store_month) | `count over 'rental.rental_id'` |

## Additional terms

_Terms the business uses that are not yet in a mart description._
