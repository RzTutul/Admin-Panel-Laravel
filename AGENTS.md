# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

Laravel 5.8 contract management system with an admin dashboard (SB Admin 2 theme) and a public landing page (New Age theme). Core functionality is CRUD operations on contracts (name, email, phone, address).

### Database

The dev environment uses **SQLite** (`database/database.sqlite`) instead of MySQL. The `.env` file must set `DB_CONNECTION=sqlite` and `DB_DATABASE=/workspace/database/database.sqlite`. Run `php artisan migrate` after creating the SQLite file.

### Missing scaffold file

The repo is missing the standard Laravel `public/index.php` entry point. This file was added in a commit on the dev branch. If it's absent, copy the standard Laravel 5.8 `public/index.php` scaffold (defines `LARAVEL_START`, requires `vendor/autoload.php` and `bootstrap/app.php`, boots the HTTP kernel).

### Running the app

- **Dev server**: `php artisan serve --host=0.0.0.0 --port=8000`
- **Tests**: `./vendor/bin/phpunit`
- **Frontend build**: `npm run dev` (Laravel Mix / Webpack; pre-compiled assets exist in `public/js` and `public/css`)
- **Routes**: see `routes/web.php` — login page at `/`, admin at `/adminpage`, landing at `/homepage`, contract CRUD at `/contract`, `/insertData`, etc.

### Gotchas

- There is no real authentication — the login page links directly to the admin page without credential verification.
- The `package.json` uses npm (no lockfile present). `npm install` then `npm run dev` compiles SCSS/JS assets.
- PHPUnit config (`phpunit.xml`) uses array drivers for cache/session/mail so tests don't need a database connection.
