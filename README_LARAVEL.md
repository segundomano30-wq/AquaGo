# AquaGo (Laravel 12) — Phases 1–5 (Windows / XAMPP)

All modules of the plain-PHP AquaGo are now written in Laravel: auth + roles, dashboard, online ordering, My orders, tracking, receipts,
notifications, profile, digital order logbook, delivery scheduling, water quality, sales + container inventory, reports, user management,
activity logs and station/pricing settings. It uses the SAME `aquago_db` database. The plain-PHP project is not touched.

## 1. Apply the files
1. Stop the server (Ctrl+C where `php artisan serve` is running).
2. Extract `aquago-laravel-update.zip` into `C:\xampp\htdocs\` and choose **Replace**. It never contains `.env`, so your APP_KEY and DB settings stay.
   PowerShell:  `Expand-Archive -Path "$env:USERPROFILE\Downloads\aquago-laravel-update.zip" -DestinationPath C:\xampp\htdocs -Force`
3. Make sure the 3 default Laravel migrations are deleted (they clash with the existing `users` table):
```
cd C:\xampp\htdocs\aquago-laravel
del database\migrations\0001_01_01_000000_create_users_table.php
del database\migrations\0001_01_01_000001_create_cache_table.php
del database\migrations\0001_01_01_000002_create_jobs_table.php
```
4. phpMyAdmin -> `aquago_db` -> Import -> `database/sql/laravel_phase1.sql` (adds `users.remember_token`; safe to run again; no data touched). Skip if you already did.
5. The latest plain-PHP `aquago.sql` must be imported (demo users, containers, settings, sample orders). No other database change is needed.

## 2. Run
```
cd C:\xampp\htdocs\aquago-laravel
composer dump-autoload
php artisan optimize:clear
php artisan route:list
php artisan test
php artisan serve
```
Open http://127.0.0.1:8000 . Never run `migrate:fresh` or `db:seed` against aquago_db.
`php artisan test` uses a throw-away SQLite memory database and refuses to run on anything else.

## 3. Demo accounts (password `password` for all)
| Role | Username | Notes |
|---|---|---|
| Administrator | `admin` | everything |
| Staff | `lea`, `luis` | logbook, deliveries (own), water quality, container inventory, reports |
| Delivery staff | `ben` | assigned demo order AG-1048 |
| Customer | `maria` | owns AG-1048; places orders |

## 4. Manual test on MySQL (do this before Monday)
1. `maria`: Online ordering -> place an order (3 gallons) -> it opens its detail page -> My orders / Order tracking show it -> Receipt opens.
2. `maria`: open `/logbook`, `/dashboard`, `/users`, `/sales` -> each must show 403. Open another customer's order URL -> 403.
3. `lea`: Digital order logbook -> open Maria's order -> **Mark as Preparing** (containers go Ready -> Filled). Try Cancel (not offered to staff).
4. `lea`: Encode order -> walk-in, Completed & paid -> appears in the logbook and in Sales as a sale.
5. `admin`: Delivery scheduling -> **Schedule delivery** -> choose Maria's order -> assign `ben`.
6. `ben`: Delivery scheduling (sees only his own) -> Update to Out for delivery -> Delivered.
7. `maria`: Notifications show each status change; order is Delivered; `admin`: Sales & inventory shows today's sale; container counts changed; Reports -> print / CSV.
8. `lea`: Water quality -> Add test record (upload a PDF) -> View report; `lea` cannot delete tests or edit permits.
9. `admin`: User management (add/edit/deactivate), Activity logs, Station & pricing (change price, close station -> customers cannot order).
10. Sign out, then press Back -> must return to Sign in.

## 5. Tests included (`php artisan test`)
Phase1Test (auth, roles, reset, dashboard), Phase2Test (ordering, duplicate-submit guard, customer isolation, notifications, profile),
Phase3Test (logbook permissions, order processing, inventory reservation/rollback, delivery assignment/updates, staff isolation),
Phase4Test (water quality + uploads, sales numbers, stock rules, reports), Phase5Test (users, activity logs, settings, full URL permission matrix).

## 6. Known limitations
- No Calendar view in Delivery scheduling (List only). Customers cannot cancel their own orders.
- Forgot-password shows the reset link on screen (XAMPP has no mail server).
- Bootstrap and icons load from a CDN, so the browser needs internet.
- Container movement assumes one container per gallon ordered online.


## Update: access tightening, branding and fixes
- **Staff dashboard** no longer shows sales amounts (admin only). Staff still see counts, orders and deliveries.
- **GCash and container deposit removed** from ordering, the walk-in form and Station & pricing (payment is cash). Old orders keep their data.
- **Customers can cancel their own order** while it is still *Pending* (not after the station starts preparing it).
- **Only the administrator can edit an order.** Staff can still process, mark paid and update their assigned deliveries.
- **Logo and gallon photo** (Aqua GemVJ) are on the login page, station page, receipt, ordering page, register/forgot pages and the browser tab icon. The station address and phone numbers come from the logo (`config/aquago.php`).
- **Friendly 500 page** when `APP_DEBUG=false`.

## Debug on / off
While testing keep `APP_DEBUG=true` in `.env` (shows the exact error). Right before the review switch it off so no code or queries are shown:
```
(Get-Content .env) -replace 'APP_DEBUG=true','APP_DEBUG=false' | Set-Content .env
php artisan config:clear
```
To turn it back on: replace `false` with `true` the same way. Errors are always written to `storage\logs\laravel.log`.
