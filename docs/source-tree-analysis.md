# Source Tree Analysis

## Directory Structure

```
project-boilerplate/
├── .claude/                    # Claude Code configuration
│   └── commands/bmad/         # BMAD skill commands
├── .cursor/                    # Cursor IDE configuration
│   └── rules/                 # AI coding rules
├── .github/                    # GitHub configuration
│   └── workflows/             # CI/CD workflows
│       └── test-cases.yml     # Test automation
├── _bmad/                      # BMAD Method integration
│   ├── _config/               # Agent customizations
│   ├── bmm/                   # BMM module (workflows, agents)
│   └── core/                  # Core BMAD components
├── _bmad-output/              # BMAD output artifacts
│   └── implementation-artifacts/
├── config/                     # Django configuration [CRITICAL]
│   ├── __init__.py
│   ├── asgi.py               # ASGI application
│   ├── wsgi.py               # WSGI application
│   ├── urls.py               # Root URL configuration
│   ├── settings/             # Settings module [CRITICAL]
│   │   ├── __init__.py
│   │   ├── base.py           # Base settings (shared)
│   │   ├── dev.py            # Development settings
│   │   ├── stage.py          # Staging settings
│   │   ├── prod.py           # Production settings
│   │   ├── test.py           # Test settings
│   │   ├── constance.py      # Dynamic settings config
│   │   ├── flowerconfig.py   # Flower configuration
│   │   ├── sendgrid.py       # Email configuration
│   │   └── sentry.py         # Error tracking config
│   ├── requirements/          # Dependencies [CRITICAL]
│   │   ├── base.txt          # Core dependencies
│   │   ├── dev.txt           # Development extras
│   │   ├── stage.txt         # Staging extras
│   │   ├── prod.txt          # Production extras
│   │   └── test.txt          # Test dependencies
│   ├── env/                   # Environment templates
│   │   └── .env.example      # Environment template
│   └── nginx/                 # Web server config
│       ├── stage.conf        # Staging nginx
│       └── prod.conf         # Production nginx
├── project/                    # Main Django project [CRITICAL]
│   ├── __init__.py
│   ├── celery.py             # Celery app configuration [ENTRY]
│   ├── core/                  # Core app [CRITICAL]
│   │   ├── __init__.py
│   │   ├── admin.py          # Admin configuration
│   │   ├── apps.py           # App configuration
│   │   ├── models.py         # Core models
│   │   ├── views.py          # Core views
│   │   ├── tests.py          # Core tests
│   │   ├── paginations.py    # Pagination classes
│   │   ├── api/v1/           # API endpoints
│   │   │   ├── urls.py       # API URL routing
│   │   │   └── views.py      # Health check views
│   │   ├── logging/          # Logging utilities
│   │   │   └── handler.py    # Custom log handler
│   │   ├── middleware/       # Custom middleware
│   │   │   └── logging.py    # Request logging
│   │   └── migrations/       # Database migrations
│   ├── users/                 # Users app [CRITICAL]
│   │   ├── __init__.py
│   │   ├── admin.py          # User admin
│   │   ├── apps.py           # App configuration
│   │   ├── models.py         # User model [IMPORTANT]
│   │   ├── managers.py       # Custom user manager
│   │   ├── views.py          # User views
│   │   ├── tests.py          # User tests
│   │   ├── adapter.py        # Allauth adapter
│   │   ├── fields.py         # Custom fields
│   │   ├── password_validation.py  # Password rules
│   │   ├── api/v1/           # User API
│   │   │   ├── serializers.py # DRF serializers
│   │   │   ├── urls.py       # API routes
│   │   │   └── views.py      # API views
│   │   └── migrations/       # User migrations
│   └── templates/             # Django templates
│       └── account/          # Auth templates
├── scripts/                    # Utility scripts
├── docs/                       # Project documentation
├── .coveragerc                # Coverage configuration
├── .dockerignore              # Docker ignore rules
├── .gitignore                 # Git ignore rules
├── .pre-commit-config.yaml    # Pre-commit hooks
├── docker-compose.dev.yml     # Dev environment [ENTRY]
├── docker-compose.stage.yml   # Staging environment
├── docker-compose.prod.yml    # Production environment
├── docker-compose.test.yml    # Test environment
├── Dockerfile                 # Container image [ENTRY]
├── init-letsencrypt.sh       # SSL setup script
├── Makefile                   # Build commands [ENTRY]
├── manage.py                  # Django CLI [ENTRY]
├── pyproject.toml            # Python project config
├── README.md                  # Project readme
└── setup.cfg                  # Setup configuration
```

## Critical Directories

| Directory | Purpose | Key Files |
|-----------|---------|-----------|
| `config/settings/` | Environment-specific Django settings | `base.py`, `dev.py`, `prod.py` |
| `config/requirements/` | Python dependencies per environment | `base.txt`, `dev.txt` |
| `project/core/` | Core functionality (health, middleware) | `api/v1/views.py` |
| `project/users/` | User authentication and management | `models.py`, `api/v1/` |

## Entry Points

| Entry Point | File | Purpose |
|-------------|------|---------|
| **Django CLI** | `manage.py` | Django management commands |
| **WSGI** | `config/wsgi.py` | Production server entry |
| **ASGI** | `config/asgi.py` | Async server entry |
| **Celery** | `project/celery.py` | Task worker entry |
| **Docker** | `docker-compose.dev.yml` | Container orchestration |
| **Makefile** | `Makefile` | Build automation |

## API Routes Structure

```
/api/
├── v1/
│   ├── core/              # Core endpoints (health check)
│   └── users/             # User/auth endpoints
├── docs/                  # Swagger UI
└── redoc/                 # ReDoc UI
```
