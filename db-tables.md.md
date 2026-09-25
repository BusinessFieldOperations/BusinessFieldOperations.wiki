# Field Reports — Database Reference

Supabase/Postgres schema for the field-reports app: merchants and promoters log store visits (GPS, photos, inventory), plus a small CRM. This doc is a quick reference for frontend devs (what to send/expect) and backend devs (what's enforced at the DB level).

## Roles

`profiles.role` is one of: **merchant**, **promoter**, **administrator** (default `promoter`).
`profiles.is_active` gates report/contact creation — inactive users are blocked by RLS.

## ER Diagram

```mermaid
erDiagram
  profiles ||--o{ merchant_reports : submits
  profiles ||--o{ promoter_reports : submits
  profiles ||--o{ contacts : owns
  clients ||--o{ products : has
  clients ||--o{ merchant_reports : "visited"
  clients ||--o{ promoter_reports : "visited"
  states ||--o{ merchant_reports : located_in
  states ||--o{ promoter_reports : located_in
  merchant_reports ||--o{ merchant_report_salesfloors : has
  merchant_reports ||--o{ merchant_report_inventory : has
  merchant_report_salesfloors ||--o{ merchant_report_inventory : contains
  products ||--o{ merchant_report_inventory : counted_in
  promoter_reports ||--o{ promoter_report_details : has
  products ||--o{ promoter_report_details : counted_in
```

---

## Tables

### `profiles`
| Column | Type | Notes |
|---|---|---|
| id | uuid, PK | = `auth.users.id` |
| first_name, last_name | text | required |
| ci | text | unique, nullable |
| role | enum | `merchant` \| `promoter` \| `administrator` |
| is_active | boolean | default `true` |

### Catalogs
| Table | Key columns | Notes |
|---|---|---|
| `brands` | `name` (PK) | lookup only |
| `categories` | `name` (PK) | lookup only |
| `states` | `id` (PK), `name` | |
| `clients` | `id` uuid (PK), `name`, `rif` | both unique |
| `clients_states` | `client_id` + `state_id` | join table: which states a client operates in |

All catalogs: everyone authenticated can `SELECT`, only admin can write.

### `products`
| Column | Type | Notes |
|---|---|---|
| id | uuid, PK | |
| name | text | unique |
| client_id | uuid → clients | |
| units_per_package | numeric | must be > 0 |
| brand | text → brands.name | FK is the name, not an id |
| category | text → categories.name | FK is the name, not an id |
| display_quantity | text | free text, e.g. "500ml" |
| sku | text | unique, nullable |

### Merchant reports
**`merchant_reports`** — one per visit.
| Column | Notes |
|---|---|
| merchant_id | → profiles, must have role `merchant` and be active |
| client_id, state_id, zone, stablishment | location context |
| latitude, longitude, location_accuracy_m | lat/long required, range-checked |
| arrival_photo_path, departure_photo_path | both required (non-empty) |
| observations | free text |
| no_inventory | boolean — if `true`, no inventory rows may be inserted for this report (enforced by trigger) |

**`merchant_report_salesfloors`** — named sales-floor areas per report (a report can have several; one stockroom implicit).

**`merchant_report_inventory`** — per product, per report, per salesfloor.
| Column | Notes |
|---|---|
| salesfloor_id | `NULL` = stockroom, otherwise → a salesfloor on the same report |
| good_units, damaged_units, expired_units | each ≥ 0 |
| total_units | **generated**, don't write to it |
| uniqueness | one row per (report, product, salesfloor) |

### Promoter reports
**`promoter_reports`** — one per visit.
| Column | Notes |
|---|---|
| promoter_id | → profiles, must have role `promoter` and be active |
| client_id, state_id, zone, stablishment | location context |
| latitude, longitude, location_accuracy_m | lat/long required, range-checked |
| arrival_photo_path | required (no departure photo for promoters) |

**`promoter_report_details`** — per product, per report.
| Column | Notes |
|---|---|
| initial_inventory, final_inventory, restocked_units | each ≥ 0 |
| total_sales | **generated** = `initial_inventory + restocked_units - final_inventory` |
| constraint | `final_inventory <= initial_inventory + restocked_units` |

### CRM — `contacts`
Each user keeps their own address book.
| Column | Notes |
|---|---|
| owner_id | → profiles |
| first_name, last_name | required |
| id_document, email | optional (email format checked if present) |
| extra_fields | jsonb, free-form key:value |

### Storage — `report-photos` bucket
Private bucket, 10 MB limit, images only (`jpeg`/`png`/`webp`/`heic`).
Upload path **must** start with the uploader's own `uid`, e.g. `{auth.uid()}/report-123-arrival.jpg` — anything else is rejected by policy.

---

## Access control (RLS) at a glance

| Table(s) | Read | Write |
|---|---|---|
| `profiles` | own row; admin sees all | admin only |
| catalogs (`brands`, `categories`, `states`, `clients`, `clients_states`, `products`) | all authenticated users | admin only |
| `merchant_reports` + salesfloors + inventory | own reports; admin sees all | **insert-only**, own reports as `merchant`. No update/delete policy exists for anyone, admin included — reports are immutable once submitted |
| `promoter_reports` + details | own reports; admin sees all | same: **insert-only**, no update/delete for anyone |
| `contacts` | own contacts; admin sees all | owner can insert/update/delete their own **only** — admin's write policies are not in place yet, so admin currently can't edit/delete other users' contacts despite being able to view them |
| `storage.objects` (report-photos) | own folder; admin reads all | own folder only |

---

## Auth notes

- Signing up a user in `auth.users` auto-creates a `profiles` row (trigger `handle_new_user`), using `raw_user_meta_data.first_name/last_name` and `raw_app_meta_data.role` (defaults to `promoter`).
- Admins can create users directly via the `create_user_by_admin(email, password, first_name, last_name, role)` RPC — admin-only, creates both the `auth.users` and `profiles` rows in one call.