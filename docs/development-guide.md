# Development Guide

## Prerequisites

- Python 3.10+
- Docker & Docker Compose
- Make (optional, but recommended)
- Git

## Quick Start

### 1. Clone and Setup Environment

```bash
# Clone repository
git clone <repo-url>
cd project-boilerplate

# Copy environment file
cp config/env/.env.example .env

# Update .env with your settings
```

### 2. Start Development Server

```bash
# Build and start all containers
make dev.build
make dev.up.d

# Or in one command (attached mode)
make dev.up
```

### 3. Access Services

| Service | URL | Purpose |
|---------|-----|---------|
| Django API | http://localhost:8000 | Main application |
| Swagger Docs | http://localhost:8000/api/docs/ | API documentation |
| Flower | http://localhost:5555 | Celery monitoring |
| PostgreSQL | localhost:5432 | Database |
| Redis | localhost:6379 | Cache/Queue |

## Environment Configuration

### Environment File (.env)

```bash
# Database
POSTGRES_DB=project_db
POSTGRES_USER=project_user
POSTGRES_PASSWORD=secure_password

# Django
DJANGO_SECRET_KEY=your-secret-key
DJANGO_DEBUG=True
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1

# Project
PROJECT=project  # Used in docker-compose

# Email (optional)
SENDGRID_API_KEY=your-key
```

### Settings Files

| File | Purpose |
|------|---------|
| `config/settings/base.py` | Shared settings |
| `config/settings/dev.py` | Development (DEBUG=True) |
| `config/settings/stage.py` | Staging environment |
| `config/settings/prod.py` | Production (DEBUG=False) |
| `config/settings/test.py` | Test runner settings |

## Common Commands

### Docker/Make Commands

```bash
# Environment: dev | stage | prod
# Replace 'dev' with appropriate env

# Build containers
make dev.build

# Start containers (detached)
make dev.up.d

# Start containers (attached - see logs)
make dev.up

# Stop containers
make dev.down

# Restart containers
make dev.restart

# View logs
make dev.logs

# Open Django container shell
make dev.dcshell

# Open Django Python shell
make dev.dshell

# Open Django IPython shell
make dev.ipshell
```

### Django Commands

```bash
# Create migrations
make dev.makemigrations

# Apply migrations
make dev.migrate

# Collect static files
make dev.collectstatic

# Create superuser (inside container)
make dev.dcshell
python manage.py createsuperuser
```

### Database Commands

```bash
# PostgreSQL CLI
make dev.psql

# Redis CLI
make dev.rediscli
```

### Dependency Management

```bash
# Add package to config/requirements/base.in
# Then compile requirements
make cr
```

## Testing

### Run Tests

```bash
# Run all tests
make test

# Run with coverage (generates htmlcov/)
make test
```

### CI/CD

Tests run automatically on push to `develop` or `main` branches via GitHub Actions (`.github/workflows/test-cases.yml`).

## Code Style

### Pre-commit Hooks

```bash
# Install pre-commit
pip install pre-commit

# Activate hooks
pre-commit install

# Run manually
pre-commit run --all-files
```

### Formatting

| Tool | Purpose | Config |
|------|---------|--------|
| **Black** | Code formatter | `pyproject.toml` (line-length: 120) |
| **isort** | Import sorter | `pyproject.toml` (black profile) |

## Creating a New App

### 1. Generate App Structure

```bash
# Inside container
make dev.dcshell
python manage.py startapp myapp project/myapp
```

### 2. Configure App

```python
# project/myapp/apps.py
class MyappConfig(AppConfig):
    default_auto_field = 'django.db.models.BigAutoField'
    name = 'project.myapp'  # Full path
```

### 3. Register App

```python
# config/settings/base.py
LOCAL_APPS = [
    'project.core',
    'project.users',
    'project.myapp',  # Add here
]
```

### 4. Add API Endpoints

```python
# project/myapp/api/v1/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('items/', views.ItemListView.as_view()),
]

# config/urls.py - add to urlpatterns
path('api/v1/myapp/', include('project.myapp.api.v1.urls')),
```

## Adding Celery Tasks

### 1. Create Task File

```python
# project/myapp/tasks.py
from project.celery import app

@app.task(bind=True)
def process_data(self, data_id):
    """Process data asynchronously."""
    # Task implementation
    pass
```

### 2. Call Task

```python
# From views or services
from project.myapp.tasks import process_data

# Async execution
process_data.delay(data_id)

# With countdown (seconds)
process_data.apply_async(args=[data_id], countdown=60)
```

### 3. Scheduled Tasks

Use Django Admin > Periodic Tasks to configure Celery Beat schedules.

## Deployment

### SSL Setup (Stage/Prod)

```bash
# Update domain in config/nginx/stage.conf or prod.conf
# Run Let's Encrypt setup
sudo ./init-letsencrypt.sh example.com 0 docker-compose.stage.yml
```

### Production Deployment

```bash
# Build production containers
make prod.build

# Start production
make prod.up.d

# Run migrations
make prod.migrate

# Collect static
make prod.collectstatic
```

## Troubleshooting

### Container Issues

```bash
# View all container logs
make dev.logs

# Attach to specific container
make dev.attach CONTAINER=django

# Rebuild from scratch
make dev.down
docker system prune -a
make dev.build
make dev.up.d
```

### Database Issues

```bash
# Reset database
make dev.down
docker volume rm project_postgres_data
make dev.up.d
make dev.migrate
```

### Celery Issues

```bash
# Check Flower dashboard
http://localhost:5555

# View Celery logs
docker-compose -f docker-compose.dev.yml logs celery
```
