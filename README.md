# laravel (incomplete skeleton)

Status (2026-12-19): this repo holds only the outer skeleton files (`artisan`, `composer.json`/`composer.lock`, `server.php`, `webpack.mix.js`, `phpunit.xml`, `database.sql`, `_ide_helper.php`). The application folders (`app/`, `config/`, `routes/`, `resources/`, `public/`) and the Botble `platform/` packages referenced in `composer.json` are not in the repo, so it cannot run or deploy as-is. Nothing has been deleted.

## Convert it into a runnable app
1. Start from a full Laravel 8 / Botble CMS checkout of the same version (composer.json requires `laravel/framework ^8.12` and `botble/* *@dev`).
2. Restore the missing `app/`, `config/`, `routes/`, `resources/`, `public/` and `platform/` folders into this repo.
3. `composer install`, create `.env` from `.env.example`, set database settings, `php artisan key:generate && php artisan migrate`.

Security note: a `.env` file was committed in this repo's history in the past and removed from HEAD earlier; any keys that were in it should be rotated. No secret values are recorded here.
