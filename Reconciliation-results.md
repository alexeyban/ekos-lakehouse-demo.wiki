<!-- ekos-docs:managed -->
# Reconciliation results

> Evidence collected 2026-10-21 16:35 UTC at pipeline commit `c86ac88`.

Each table is compared between the source and bronze on every run. A tier that agrees proves nothing unless the planted control — one deliberately altered row — is detected; a missed control marks the result **unverified**.

| Table | Verdict | Tiers | Control | Not compared | Control detail |
|---|---|---|---|---|---|
| [public.actor](public.actor) | ✅ green | V1: ✅<br>V2: ✅<br>V3: ✅ | fired |  | one row's last_update changed in the query |
| [public.address](public.address) | ✅ green | V1: ✅<br>V2: ✅<br>V3: ✅ | fired |  | one row's last_update changed in the query |
| [public.category](public.category) | ✅ green | V1: ✅<br>V2: ✅<br>V3: ✅ | fired |  | one row's last_update changed in the query |
| [public.city](public.city) | ✅ green | V1: ✅<br>V2: ✅<br>V3: ✅ | fired |  | one row's last_update changed in the query |
| [public.country](public.country) | ✅ green | V1: ✅<br>V2: ✅<br>V3: ✅ | fired |  | one row's last_update changed in the query |
| [public.customer](public.customer) | ✅ green | V1: ✅<br>V2: ✅<br>V3: ✅ | fired |  | one row's loyalty_tier changed in the query |
| [public.film](public.film) | ✅ green | V1: ✅<br>V2: ✅<br>V3: ✅ | fired | special_features (text[]) | one row's length_hours changed in the query |
| [public.film_actor](public.film_actor) | ✅ green | V1: ✅<br>V2: ✅<br>V3: ✅ | fired |  | one row's last_update changed in the query |
| [public.film_category](public.film_category) | ✅ green | V1: ✅<br>V2: ✅<br>V3: ✅ | fired |  | one row's last_update changed in the query |
| [public.film_embedding](public.film_embedding) | ✅ green | V1: ✅<br>V2: ✅<br>V3: ✅ | fired | embedding (vector(20)) | one row's last_update changed in the query |
| [public.inventory](public.inventory) | ✅ green | V1: ✅<br>V2: ✅<br>V3: ✅ | fired |  | one row's last_update changed in the query |
| [public.language](public.language) | ✅ green | V1: ✅<br>V2: ✅<br>V3: ✅ | fired |  | one row's last_update changed in the query |
| [public.payment](public.payment) | ✅ green | V1: ✅<br>V2: ✅<br>V3: ✅ | fired |  | one row's uuid changed in the query |
| [public.rental](public.rental) | ✅ green | V1: ✅<br>V2: ✅<br>V3: ✅ | fired |  | one row's uuid changed in the query |
| [public.staff](public.staff) | ✅ green | V1: ✅<br>V2: ✅<br>V3: ✅ | fired |  | one row's picture changed in the query |
| [public.store](public.store) | ✅ green | V1: ✅<br>V2: ✅<br>V3: ✅ | fired |  | one row's last_update changed in the query |
