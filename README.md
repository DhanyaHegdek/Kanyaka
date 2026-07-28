# Kanyaka

Kanyaka is a Django-based staff/admin backend for a Shopify jewelry store. It lets staff manage products (manually or via bulk CSV upload), tracks orders and gold rates, syncs with Shopify through its GraphQL/REST Admin API, and receives Shopify webhooks to keep the local database in sync.

## Features

### Products (`products` app)
- **Manual product upload** (`/products/manual-upload/`) — a form to add a single product (title, description, price, compare-at price, jewelry type, metal type, stone type, purity, weight, quantity, SKU, barcode, tags, etc.), which creates the product directly in Shopify via GraphQL and mirrors it to the local `Product` model.
- **Bulk product upload** (`/products/bulk-upload/`) — upload a CSV of products, which gets converted to JSONL and pushed through Shopify's staged-upload + bulk operation GraphQL flow.
- **Bulk operation status** (`/products/bulk-status/`) — JSON endpoint to poll the status of an in-progress Shopify bulk operation.
- **Staff product list** (`/products/staff/products/`) — view all locally synced products.
- **Edit / delete product** (`/products/staff/products/<id>/edit/`, `/products/staff/products/<id>/delete/`) — updates or deletes the product in Shopify first, then locally.
- **Sync from Shopify** (`/products/sync/`) — pulls all products from Shopify (paginated) and upserts them into the local database.
- **Shopify product webhook** (`/products/webhooks/shopify/product-create/`) — receives product-create events from Shopify and updates the local DB.

### Orders (`orders` app)
- **Shopify order webhook** (`/webhook/order/`) — verifies the Shopify HMAC signature, then stores incoming orders in the local `Order` model.
- **Staff order list** (`/webhook/staff/orders/` and `/staff/orders/`) — view all orders synced from Shopify.

### Business / Staff panel (`business` app)
- **Staff panel** (`/staff-panel/`) — main staff landing page.
- **Dashboard** (`/dashboard/`) — shows the current gold rate.
- **Update gold rate** (`/update-rate/`) — staff can log new 24K/22K gold rates (`GoldRate` model), used for pricing jewelry.
- **Staff orders / products views** — shared with the apps above.

### API (`api` app, via Django REST Framework)
- **`/api/gold-rate/`** — returns the latest 24K/22K gold rate as JSON.
- **`/api/test/`** — a debug endpoint that pulls products directly from Shopify's REST Admin API.

### Auth
- Staff log in at `/staff/login/` / `/staff/logout/` using Django's built-in auth views. Most staff/product/order views require `@login_required`.

## Tech Stack

- **Framework:** Django 6.0
- **API:** Django REST Framework
- **Database:** PostgreSQL (via `psycopg2-binary`)
- **External integration:** Shopify Admin GraphQL & REST APIs
- **CORS:** django-cors-headers
- **Static files:** WhiteNoise
- **Server:** Gunicorn
- **Config:** python-dotenv

## Project Structure

```
Kanyaka/
├── core/           # Django project root (settings, urls, wsgi/asgi)
├── api/            # Gold rate + Shopify debug API (DRF)
├── business/       # Staff panel, dashboard, gold rate management
├── orders/         # Order webhook + local order tracking
├── products/       # Manual/bulk product upload, Shopify sync, product CRUD
├── static/css/     # Static assets
├── templates/      # HTML templates (staff login, dashboard, product forms, etc.)
├── manage.py
├── requirements.txt
├── Dockerfile
└── Procfile
```

## Routes Summary

| Path                                                  | Purpose                                    |
|--------------------------------------------------------|---------------------------------------------|
| `/`                                                    | Redirects to `/staff/login/`                |
| `/staff/login/`, `/staff/logout/`                      | Staff authentication                        |
| `/admin/`                                              | Django admin panel                          |
| `/staff-panel/`, `/dashboard/`, `/update-rate/`         | Staff dashboard & gold rate management       |
| `/staff/orders/`, `/webhook/staff/orders/`              | View synced orders                          |
| `/webhook/order/`                                       | Shopify order webhook (HMAC-verified)       |
| `/products/manual-upload/`                              | Add a single product                        |
| `/products/bulk-upload/`                                | Bulk-upload products via CSV                |
| `/products/bulk-status/`                                | Check bulk upload job status                |
| `/products/sync/`                                       | Pull all products from Shopify              |
| `/products/staff/products/`                             | View local product list                     |
| `/products/staff/products/<pk>/edit/`                   | Edit a product (Shopify + local)            |
| `/products/staff/products/<pk>/delete/`                 | Delete a product (Shopify + local)          |
| `/products/webhooks/shopify/product-create/`            | Shopify product-create webhook              |
| `/api/gold-rate/`                                       | JSON: latest gold rate                      |
| `/api/test/`                                            | Debug: fetch products from Shopify directly |

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/DhanyaHegdek/Kanyaka.git
cd Kanyaka
```

### 2. Create a virtual environment and install dependencies

```bash
python3 -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```
SHOPIFY_ACCESS_TOKEN=your_shopify_admin_api_token
SHOPIFY_STORE=your-store.myshopify.com
SHOPIFY_WEBHOOK_SECRET=your_webhook_secret
```

> **Note:** `core/settings.py` currently has database credentials, the Shopify webhook secret, and the Django `SECRET_KEY` hardcoded rather than read from the environment. If you maintain this project, switch `DATABASES` over to the already-present (commented-out) `os.getenv(...)` version and rotate any credentials that have already been committed to version control — they're publicly visible in this repo's history.

### 4. Set up the database

`DATABASES` is currently pointed at a specific PostgreSQL instance. Either use that connection or point it at your own Postgres database in `core/settings.py`, then run:

```bash
python manage.py migrate
python manage.py createsuperuser
```

### 5. Run the development server

```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000/staff/login/` to log in as staff, then use the dashboard to manage gold rates, products, and orders. `http://127.0.0.1:8000/admin/` gives you the Django admin.

## Running with Docker

```bash
docker build -t kanyaka .
docker run -p 8000:8000 kanyaka
```

This runs the app with Gunicorn (`core.wsgi:application`) — a production WSGI server, so Django's debug error pages won't show if something breaks.

## Deployment

A `Procfile` is included for platforms like Render/Heroku:

```
gunicorn core.wsgi --bind 0.0.0.0:$PORT
```

For product/order sync to work in production, the deployed Shopify webhooks (`/webhook/order/` and `/products/webhooks/shopify/product-create/`) need to be registered in your Shopify store's webhook settings, pointing at your deployed domain.

## Security Notes

- `SECRET_KEY`, database credentials, and the Shopify webhook secret are currently hardcoded in `core/settings.py`. Move these into environment variables and rotate any that have already been exposed before deploying or sharing this repo further.
- `DEBUG = True` is set by default — turn this off in production.
- The order webhook does verify Shopify's HMAC signature; the product-create webhook does not — worth adding if it'll be exposed publicly.
