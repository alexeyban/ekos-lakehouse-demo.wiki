<!-- ekos-docs:managed -->
# Pipeline health

> Evidence collected 2026-10-21 16:35 UTC at pipeline commit `c86ac88`.

One state per table and layer, with the facts that put it there: `healthy`, `late`, `unverified` (a control missed), `failing`, `schema_pending` (an open change proposal).

| Table | Layer | State | Evidence | Cause | Last success | Last run |
|---|---|---|---|---|---|---|
| public.actor | bronze | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 3 min ago<br>reconciled green at manual-1792600489 |  | 2026-10-21 16:32 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.address | bronze | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 3 min ago<br>reconciled green at manual-1792600489 |  | 2026-10-21 16:32 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.category | bronze | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 3 min ago<br>reconciled green at manual-1792600489 |  | 2026-10-21 16:32 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.city | bronze | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 3 min ago<br>reconciled green at manual-1792600489 |  | 2026-10-21 16:32 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.country | bronze | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago<br>reconciled green at manual-1792600489 |  | 2026-10-21 16:32 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.customer | bronze | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago<br>reconciled green at manual-1792600489 |  | 2026-10-21 16:32 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.film | bronze | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago<br>reconciled green at manual-1792600489 |  | 2026-10-21 16:32 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.film_actor | bronze | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago<br>reconciled green at manual-1792600489 |  | 2026-10-21 16:32 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.film_category | bronze | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago<br>reconciled green at manual-1792600489 |  | 2026-10-21 16:32 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.film_embedding | bronze | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago<br>reconciled green at manual-1792600489 |  | 2026-10-21 16:32 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.inventory | bronze | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago<br>reconciled green at manual-1792600489 |  | 2026-10-21 16:32 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.language | bronze | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago<br>reconciled green at manual-1792600489 |  | 2026-10-21 16:32 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.payment | bronze | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago<br>reconciled green at manual-1792600489 |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.rental | bronze | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago<br>reconciled green at manual-1792600489 |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.staff | bronze | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago<br>reconciled green at manual-1792600489 |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.store | bronze | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago<br>reconciled green at manual-1792600489 |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| gold.film_catalog_by_rating | gold | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| gold.inventory_by_store_rating | gold | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| gold.rentals_by_film_rating_month | gold | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| gold.rentals_by_store_month | gold | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.actor | silver | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.address | silver | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.category | silver | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.city | silver | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.country | silver | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.customer | silver | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.film | silver | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.film_actor | silver | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.film_category | silver | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.film_embedding | silver | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.inventory | silver | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.language | silver | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.payment | silver | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.rental | silver | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.staff | silver | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
| public.store | silver | ✅ healthy | last run 8fd84c6c-ba08-408f-9b39-9776f21125e8 ok 2 min ago |  | 2026-10-21 16:33 UTC | 8fd84c6c-ba08-408f-9b39-9776f21125e8 |
