# Job Listings

Short tutorial project demonstrating a simple job listing site built with Laravel.

Contents
- `app/Models/Listing.php` — Listing model
- `app/Http/Controllers` — controllers for listing and user actions
- `resources/views/listings` — views for index/show/create/edit
- `routes/web.php` — app routes
- `database/migrations` & `database/factories` — schema and seed data

Prerequisites
- PHP 8.x, Composer
- Node.js (optional for assets)
- SQLite or MySQL

Quick Install & Run (Windows / Laragon)

1. Install PHP dependencies:

```powershell
composer install
```

2. Copy env and generate key:

```powershell
copy .env.example .env
php artisan key:generate
```

3. Configure DB in `.env` (SQLite quick setup):

```env
DB_CONNECTION=sqlite
DB_DATABASE=database/database.sqlite
```

Create the SQLite file if needed:

```powershell
New-Item database/database.sqlite -ItemType File
```

4. Run migrations and seeds:

```powershell
php artisan migrate --seed
```

5. (Optional) Install frontend deps and build:

```powershell
npm install
npm run dev
```

6. Serve the app:

```powershell
php artisan serve
```

Open http://127.0.0.1:8000

Tests

```powershell
php artisan test
```

Notes

- Seeders and factories provide sample listings and users for exploration.
- Use Laragon's virtual host if you prefer a custom local domain.

Want changes?
- I can add screenshots, a demo GIF, or a GitHub Actions CI workflow next.
