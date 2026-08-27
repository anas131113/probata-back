# Probata — Backend

Data integrity and anomaly detection API for Probata. Django REST Framework backend that lets small organizations upload structured datasets (CSV/Excel), run statistical and rule-based anomaly/fraud detection, and review findings on a severity-ranked dashboard.

This is the backend service. The frontend lives in a separate repo: [probata-front](../probata-front).

## Stack

- **Framework:** Django + Django REST Framework
- **Database:** PostgreSQL
- **Auth:** JWT (`djangorestframework-simplejwt`), role-based access control (Administrator / Analyst / Viewer)
- **Async tasks:** Celery + Redis (dataset analysis runs as a background job)
- **Detection engine:** pandas, numpy, scipy, scikit-learn
  - Duplicate detection (exact + fuzzy matching)
  - Statistical outliers (Z-score / IQR / Isolation Forest)
  - Missing/inconsistent value checks
  - Logical inconsistency rules
  - Benford's Law analysis (financial datasets)
  - Threshold-splitting detection (financial datasets)
- **Optional:** Anthropic (Claude) API for plain-language finding explanations

## Project structure

```
probata-back/
├── config/                 # settings, urls, celery.py, asgi/wsgi
├── apps/
│   ├── accounts/            # custom User, Organization, roles, JWT auth
│   ├── datasets/             # upload, column mapping, file validation
│   ├── detection/             # Celery tasks + detection engine modules
│   ├── findings/               # Finding model, severity scoring, filtering
│   ├── reports/                 # PDF/CSV export
│   ├── notifications/
│   └── audit/                    # tamper-evident (hash-chained) audit log
├── manage.py
└── requirements.txt
```

## Getting started

### Prerequisites

- Python 3.11+
- PostgreSQL 14+
- Redis (for Celery)

### Setup

```bash
git clone <this-repo-url> probata-back
cd probata-back

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt

cp .env.example .env            # fill in DB credentials, secret key, etc.

python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

### Running background workers

Dataset analysis runs asynchronously via Celery. In a separate terminal:

```bash
celery -A config worker -l info
```

Redis must be running (`redis-server`, or via Docker — see below).

### Environment variables

See `.env.example` for the full list. At minimum you'll need:

```
DJANGO_SECRET_KEY=
DEBUG=True
DATABASE_URL=postgres://user:password@localhost:5432/probata
REDIS_URL=redis://localhost:6379/0
```

## API

The API is documented via DRF's browsable API at `/api/` once the server is running. OpenAPI schema generation to be added.

## Roles

| Role | Can do |
|---|---|
| Administrator | Manage org, invite/deactivate users, view audit log |
| Analyst | Upload datasets, run analyses, review findings, export reports |
| Viewer | Read-only dashboard access, download reports |

## Status

🚧 Early development — Sprint 1 (User & Organization Management).

## License

TBD.
