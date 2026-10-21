<!-- ekos-docs:managed -->
# Gold

Marts built from written business descriptions (RFC 0195): every term resolves to a silver column or is asked back, nothing is invented, and each mart is approved by merge.

| Mart | Question | Grain | Reads | Health |
|---|---|---|---|---|
| [film_catalog_by_rating](film_catalog_by_rating) | The film catalogue per rating: how many films, their average rental rate and length, and what replacing every film would cost. | rating | public__film | ✅ healthy |
| [inventory_by_store_rating](inventory_by_store_rating) | Copies in stock and distinct film titles per store and film rating. | store, rating | public__film, public__inventory | ✅ healthy |
| [rentals_by_film_rating_month](rentals_by_film_rating_month) | Rentals and distinct renting customers per film rating per month. | rating, month | public__film, public__inventory, public__rental | ✅ healthy |
| [rentals_by_store_month](rentals_by_store_month) | Rental count per store per month. | store, month | public__inventory, public__rental | ✅ healthy |

## Marts and the silver models they read

```mermaid
flowchart LR
  gold__film_catalog_by_rating[["gold__film_catalog_by_rating"]]
  public__film["public__film"] --> gold__film_catalog_by_rating
  gold__inventory_by_store_rating[["gold__inventory_by_store_rating"]]
  public__film["public__film"] --> gold__inventory_by_store_rating
  public__inventory["public__inventory"] --> gold__inventory_by_store_rating
  gold__rentals_by_film_rating_month[["gold__rentals_by_film_rating_month"]]
  public__film["public__film"] --> gold__rentals_by_film_rating_month
  public__inventory["public__inventory"] --> gold__rentals_by_film_rating_month
  public__rental["public__rental"] --> gold__rentals_by_film_rating_month
  gold__rentals_by_store_month[["gold__rentals_by_store_month"]]
  public__inventory["public__inventory"] --> gold__rentals_by_store_month
  public__rental["public__rental"] --> gold__rentals_by_store_month
```
