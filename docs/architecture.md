# Architecture Documentation

## Overview

This Django boilerplate implements a **layered monolithic architecture** optimized for REST API development with async task processing capabilities.

## Architecture Pattern

**Pattern:** Layered Monolith with Service Layer
**Style:** RESTful API Backend

```
┌─────────────────────────────────────────────────────────────┐
│                      Client Layer                            │
│              (Web, Mobile, Third-party Apps)                 │
└─────────────────────────┬───────────────────────────────────┘
                          │ HTTPS
┌─────────────────────────▼───────────────────────────────────┐
│                     Nginx (Reverse Proxy)                    │
│                 SSL Termination, Static Files                │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                    Django Application                        │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                   API Layer (DRF)                    │    │
│  │         Views, Serializers, Permissions              │    │
│  └─────────────────────────┬───────────────────────────┘    │
│  ┌─────────────────────────▼───────────────────────────┐    │
│  │                  Service Layer                       │    │
│  │            Business Logic (recommended)              │    │
│  └─────────────────────────┬───────────────────────────┘    │
│  ┌─────────────────────────▼───────────────────────────┐    │
│  │                   Model Layer                        │    │
│  │              Django ORM, Managers                    │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
          │                    │                    │
          ▼                    ▼                    ▼
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│ PostgreSQL  │      │    Redis    │      │   Celery    │
│  Database   │      │ Cache/Queue │      │   Workers   │
└─────────────┘      └─────────────┘      └─────────────┘
```

## Component Architecture

### 1. API Layer (Django REST Framework)

```
project/
├── core/api/v1/
│   ├── urls.py        # URL routing
│   └── views.py       # ViewSets, APIViews
└── users/api/v1/
    ├── urls.py        # User routes
    ├── views.py       # User ViewSets
    └── serializers.py # Request/Response serialization
```

**Responsibilities:**
- Request/response handling
- Input validation via serializers
- Authentication/authorization
- API versioning (v1/, v2/, etc.)

### 2. Service Layer (Recommended Pattern)

```python
# project/{app}/services.py (create as needed)
class UserService:
    @staticmethod
    def create_user(validated_data):
        # Business logic here
        pass
```

**Responsibilities:**
- Business logic encapsulation
- Cross-app coordination
- External service integration
- Keep views thin

### 3. Model Layer (Django ORM)

```
project/
├── core/models.py     # Core models
└── users/models.py    # User model (custom)
```

**Responsibilities:**
- Data persistence
- Model validation
- Query managers
- Database relationships

## Authentication Architecture

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   Client     │───▶│   Django     │───▶│  Allauth     │
│              │    │   JWT Auth   │    │  (Social)    │
└──────────────┘    └──────────────┘    └──────────────┘
                           │
                    ┌──────▼──────┐
                    │ SimpleJWT   │
                    │ Access/     │
                    │ Refresh     │
                    └─────────────┘
```

**Flow:**
1. User authenticates via email/password or social login
2. JWT access token issued (short-lived)
3. Refresh token for token renewal
4. Access token in Authorization header for API calls

## Async Processing Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Django    │────▶│    Redis    │────▶│   Celery    │
│   App       │     │   Broker    │     │   Workers   │
└─────────────┘     └─────────────┘     └─────────────┘
                                               │
                    ┌─────────────┐            │
                    │   Flower    │◀───────────┘
                    │  Dashboard  │  (Monitoring)
                    └─────────────┘
                           │
                    ┌──────▼──────┐
                    │ Celery Beat │
                    │ (Scheduler) │
                    └─────────────┘
```

**Components:**
- **Celery Workers:** Execute async tasks
- **Redis:** Message broker & result backend
- **Celery Beat:** Periodic task scheduler (DB-backed)
- **Flower:** Web-based monitoring (port 5555)

## Caching Strategy

```python
# Redis caching layers
CACHES = {
    'default': {
        'BACKEND': 'django_redis.cache.RedisCache',
        'LOCATION': 'redis://redis:6379/1',
    }
}
```

**Cache Usage:**
- Session storage
- Django Constance (dynamic settings)
- API response caching (implement as needed)
- Celery result backend

## Database Architecture

**Database:** PostgreSQL 15.4

```
┌─────────────────────────────────────┐
│            PostgreSQL               │
├─────────────────────────────────────┤
│  users_customuser                   │  # Custom user model
│  django_celery_beat_*               │  # Scheduled tasks
│  django_celery_results_*            │  # Task results
│  constance_config                   │  # Dynamic settings
│  auth_*, account_*, socialaccount_* │  # Allauth tables
└─────────────────────────────────────┘
```

## Deployment Architecture

### Development
```
docker-compose.dev.yml
├── django (port 8000)
├── postgres (port 5432)
├── redis (port 6379)
├── celery
├── celery_beat
└── flower (port 5555)
```

### Production
```
docker-compose.prod.yml
├── nginx (ports 80, 443)
├── django (gunicorn)
├── postgres
├── redis
├── celery
├── celery_beat
└── certbot (SSL)
```

## Security Architecture

| Layer | Protection |
|-------|------------|
| **Transport** | HTTPS/TLS (Let's Encrypt) |
| **Authentication** | JWT tokens, Session auth |
| **Authorization** | DRF Permissions |
| **CSRF** | Django CSRF middleware |
| **XSS** | Django template escaping |
| **SQL Injection** | Django ORM parameterization |
| **CORS** | django-cors-headers |

## Extension Points

### Adding a New App

```bash
# 1. Create app
python manage.py startapp myapp project/myapp

# 2. Add to INSTALLED_APPS in config/settings/base.py

# 3. Create API structure
project/myapp/
├── api/v1/
│   ├── urls.py
│   ├── views.py
│   └── serializers.py
├── services.py  # Business logic
└── models.py
```

### Adding Celery Tasks

```python
# project/myapp/tasks.py
from project.celery import app

@app.task
def my_async_task(param):
    # Task logic
    pass
```

## Monitoring & Observability

| Tool | Purpose | Endpoint |
|------|---------|----------|
| **Health Check** | Service status | `/api/v1/core/health/` |
| **Flower** | Celery monitoring | `:5555` |
| **Swagger** | API documentation | `/api/docs/` |
| **Sentry** | Error tracking | (configure in settings) |
