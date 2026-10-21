<!-- ekos-docs:managed -->
# Silver

Clean, conformed, tested: one model per bronze table, generated from source facts (RFC 0193). Latest version per key, deletes removed, approved PII masked. [ER diagram](Silver-ER-diagram)

| Model | Relation | Source | Columns | Tests | History | Masked | Health |
|---|---|---|---|---|---|---|---|
| [public__actor](public__actor) | `silver_public.actor` | [public.actor](public.actor) | 4 | 5 |  |  | ✅ healthy |
| [public__address](public__address) | `silver_public.address` | [public.address](public.address) | 8 | 8 |  |  | ✅ healthy |
| [public__category](public__category) | `silver_public.category` | [public.category](public.category) | 3 | 4 |  |  | ✅ healthy |
| [public__city](public__city) | `silver_public.city` | [public.city](public.city) | 4 | 6 |  |  | ✅ healthy |
| [public__country](public__country) | `silver_public.country` | [public.country](public.country) | 3 | 4 |  |  | ✅ healthy |
| [public__customer](public__customer) | `silver_public.customer` | [public.customer](public.customer) | 12 | 11 |  |  | ✅ healthy |
| [public__film](public__film) | `silver_public.film` | [public.film](public.film) | 15 | 12 |  |  | ✅ healthy |
| [public__film_actor](public__film_actor) | `silver_public.film_actor` | [public.film_actor](public.film_actor) | 3 | 6 |  |  | ✅ healthy |
| [public__film_category](public__film_category) | `silver_public.film_category` | [public.film_category](public.film_category) | 3 | 6 |  |  | ✅ healthy |
| [public__film_embedding](public__film_embedding) | `silver_public.film_embedding` | [public.film_embedding](public.film_embedding) | 3 | 5 |  |  | ✅ healthy |
| [public__inventory](public__inventory) | `silver_public.inventory` | [public.inventory](public.inventory) | 4 | 7 |  |  | ✅ healthy |
| [public__language](public__language) | `silver_public.language` | [public.language](public.language) | 3 | 4 |  |  | ✅ healthy |
| [public__payment](public__payment) | `silver_public.payment` | [public.payment](public.payment) | 7 | 8 |  |  | ✅ healthy |
| [public__rental](public__rental) | `silver_public.rental` | [public.rental](public.rental) | 8 | 11 |  |  | ✅ healthy |
| [public__staff](public__staff) | `silver_public.staff` | [public.staff](public.staff) | 11 | 11 |  |  | ✅ healthy |
| [public__store](public__store) | `silver_public.store` | [public.store](public.store) | 4 | 6 |  |  | ✅ healthy |
