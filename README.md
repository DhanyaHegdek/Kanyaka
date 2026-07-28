# Kanyaka

Kanyaka is a Django-based backend for managing a Shopify-connected store — handling products, orders/webhooks, a staff admin panel, and a REST API.

## Tech Stack

- **Framework:** Django 6.0
- **API:** Django REST Framework
- **Database:** PostgreSQL (via `psycopg2-binary`)
- **CORS:** django-cors-headers
- **Static files:** WhiteNoise
- **Server:** Gunicorn
- **Config:** python-dotenv

## Project Structure

```
Kanyaka/
├── core/           # Django project root (settings, urls, wsgi/asgi)
├── api/            # REST API app
├── business/       # Business/staff-panel routes
├── orders/         # Order handling + Shopify webhooks
├── products/        # Product management
├── static/css/     # Static assets
├── templates/      # HTML templates (staff login, etc.)
├── manage.py
├── requirements.txt
├── Dockerfile
└── Procfile
```

## Routes

| Path              | Purpose                          |
|-------------------|-----------------------------------|
| `/`               | Redirects to `/staff/login/`     |
| `/staff/login/`   | Staff login page                 |
| `/staff/logout/`  | Staff logout                     |
| `/admin/`         | Django admin panel               |
| `/api/`           | REST API endpoints                |
| `/products/`      | Product management routes         |
| `/webhook/`       | Shopify webhook endpoint          |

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
SHOPIFY_ACCESS_TOKEN=your_shopify_token
SHOPIFY_WEBHOOK_SECRET=your_webhook_secret
```

> **Note:** Database credentials are currently hardcoded in `core/settings.py` rather than pulled from the environment. If you're maintaining this project, it's worth moving `DATABASES` over to the already-present (commented-out) `os.getenv(...)` version, and rotating any credentials that have been committed to version control.

### 4. Set up the database

By default `DATABASES` points at a PostgreSQL instance. Either use that connection or point it at your own Postgres database in `core/settings.py`, then run:

```bash
python manage.py migrate
python manage.py createsuperuser
```

### 5. Run the development server

```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000/staff/login/` to log in, or `http://127.0.0.1:8000/admin/` for the Django admin.

## Running with Docker

```bash
docker build -t kanyaka .
docker run -p 8000:8000 kanyaka
```

This runs the app with Gunicorn (`core.wsgi:application`) — a production WSGI server, so debug pages won't be shown if something errors out.

## Deployment

A `Procfile` is included for platforms like Render/Heroku:

```
gunicorn core.wsgi --bind 0.0.0.0:$PORT
```

## Security Notes

- `SECRET_KEY`, database credentials, and the Shopify webhook secret are currently hardcoded in `core/settings.py`. Before deploying or sharing this repo publicly, move all secrets into environment variables and rotate any that have already been exposed.
- `DEBUG = True` is set by default — turn this off in production.
