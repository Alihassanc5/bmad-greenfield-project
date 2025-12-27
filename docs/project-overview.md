# Project Overview: Django Boilerplate

## Executive Summary

A production-ready Django boilerplate providing a comprehensive foundation for building scalable REST APIs. Pre-configured with authentication, task queuing, caching, and containerized deployment.

## Project Classification

| Attribute | Value |
|-----------|-------|
| **Repository Type** | Monolith |
| **Project Type** | Backend API |
| **Primary Language** | Python 3.10 |
| **Framework** | Django 4.2.6 |

## Technology Stack

| Category | Technology | Version | Purpose |
|----------|------------|---------|---------|
| **Framework** | Django | 4.2.6 | Web framework |
| **API** | Django REST Framework | 3.14.0 | REST API toolkit |
| **Database** | PostgreSQL | 15.4 | Primary database |
| **Cache/Broker** | Redis | 7.2 | Caching & message broker |
| **Task Queue** | Celery | 5.2.7 | Async task processing |
| **Task Scheduler** | Celery Beat | 2.5.0 | Periodic tasks |
| **Task Monitor** | Flower | 2.0.1 | Celery monitoring |
| **Auth** | Django Allauth | 0.55.2 | Authentication with social login |
| **JWT** | SimpleJWT | 5.3.0 | JWT token authentication |
| **API Docs** | drf-yasg | 1.21.7 | Swagger/OpenAPI documentation |
| **State Machine** | Django FSM | 2.8.1 | Finite state machine |
| **Dynamic Config** | Django Constance | 3.1.0 | Runtime settings |
| **Health Checks** | django-health-check | 3.17.0 | Service health monitoring |
| **CORS** | django-cors-headers | 4.3.0 | Cross-origin requests |

## Key Features

### Authentication & Authorization
- JWT-based authentication with refresh tokens
- Social login support (Google, Facebook, etc.)
- Custom user model with email-based login

### Background Processing
- Celery workers for async task execution
- Celery Beat for scheduled/periodic tasks
- Flower dashboard for task monitoring

### API Features
- RESTful API design with DRF
- Swagger/OpenAPI documentation auto-generation
- Pagination support
- Filtering capabilities

### DevOps Ready
- Docker containerization
- Multi-environment support (dev/stage/prod/test)
- Nginx configuration for production
- SSL/TLS with Let's Encrypt
- GitHub Actions CI/CD

### Developer Experience
- Pre-commit hooks (Black, isort)
- Makefile for common commands
- IPython shell integration
- Django Extensions

## Project Structure

```
project-boilerplate/
├── config/                 # Django configuration
│   ├── settings/          # Environment-specific settings
│   ├── requirements/      # Pip requirements per environment
│   ├── env/              # Environment file templates
│   └── nginx/            # Nginx configurations
├── project/               # Main Django project
│   ├── core/             # Core app (health, middleware, pagination)
│   └── users/            # User authentication app
├── docker-compose.*.yml   # Docker configurations
├── Makefile              # Build commands
└── manage.py             # Django CLI
```

## Related Documentation

- [Architecture](./architecture.md) - Technical architecture details
- [Source Tree Analysis](./source-tree-analysis.md) - Directory structure
- [Development Guide](./development-guide.md) - Setup and development instructions
