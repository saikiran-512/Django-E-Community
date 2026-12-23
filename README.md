# Django E-Community

A Django 5.2 E-Community application with published posts, tags, comments, post
sharing, account registration, post likes, RSS feeds, search, and basic login
security. The project uses PostgreSQL and is suitable for local development or
deployment on a Django-compatible hosting platform.

## Features

- Register and sign in to an account
- Create, edit, delete, publish, and manage posts
- Browse paginated published posts
- Filter posts by tag
- View related posts and comments
- Comment on posts as an authenticated user
- Like or unlike posts
- Share posts through email
- Search posts with PostgreSQL full-text and trigram similarity
- Subscribe to an RSS feed
- Generate a sitemap
- Protect repeated login attempts with django-axes
- Render post bodies from Markdown with HTML sanitization

## Technology Stack

- Python
- Django 5.2
- PostgreSQL
- Psycopg 3
- django-taggit
- django-axes
- python-decouple
- dj-database-url
- WhiteNoise
- Markdown and nh3

## Project Structure

```text
mysite/
├── blog/
│   ├── migrations/
│   ├── static/
│   ├── templates/
│   ├── templatetags/
│   ├── feeds.py
│   ├── forms.py
│   ├── models.py
│   ├── sitemaps.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── mysite/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── manage.py
├── requirements.txt
├── .env.example
└── README.md
```

## Local Setup

### 1. Clone the repository

```powershell
git clone https://github.com/saikiran-512/Django_blog_app.git
cd Django_blog_app
```

### 2. Create a virtual environment

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure PostgreSQL

Create a database and user, for example:

```sql
CREATE DATABASE django_blog;
```

Copy `.env.example` to `.env`, then set the Django secret key, database
credentials, allowed hosts, and email settings.

```dotenv
SECRET_KEY=your-django-secret-key
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

DB_NAME=django_blog
DB_USER=your-postgresql-username
DB_PASSWORD=your-postgresql-password
DB_HOST=localhost
DB_PORT=5432

EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-gmail-app-password
DEFAULT_FROM_EMAIL=your-email@gmail.com
```

A `DATABASE_URL` environment variable can be used instead of the individual
database settings:

```dotenv
DATABASE_URL=postgresql://user:password@localhost:5432/django_blog
```

### 5. Apply migrations

The migrations enable PostgreSQL trigram search support:

```powershell
python manage.py migrate
```

### 6. Create an administrator

```powershell
python manage.py createsuperuser
```

### 7. Run the application

```powershell
python manage.py runserver
```

Open <http://127.0.0.1:8000/>. The root URL redirects to `/blog/`.

## Useful URLs

- Blog: <http://127.0.0.1:8000/blog/>
- Registration: <http://127.0.0.1:8000/blog/register/>
- Login: <http://127.0.0.1:8000/accounts/login/>
- Administration: <http://127.0.0.1:8000/admin/>
- RSS feed: <http://127.0.0.1:8000/blog/feed/>
- Sitemap: <http://127.0.0.1:8000/sitemap.xml>

## Running Tests

Run the Django test suite:

```powershell
python manage.py test
```

## Production Notes

- Set `DEBUG=False` and provide explicit `ALLOWED_HOSTS`.
- Use a strong, confidential `SECRET_KEY`.
- Configure `DATABASE_URL` or the PostgreSQL `DB_*` environment variables.
- Configure `CSRF_TRUSTED_ORIGINS` for HTTPS deployments.
- Use a real SMTP provider for email sharing.
- Collect static files during deployment:

  ```powershell
  python manage.py collectstatic --no-input
  ```
