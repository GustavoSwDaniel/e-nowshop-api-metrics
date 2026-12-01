# e-nowshop-api-metrics

Metrics service of the e-nowshop e-commerce study project: a single endpoint that aggregates order, revenue and user figures for the admin dashboard. See the overview in [e-nowshop-api-user](https://github.com/GustavoSwDaniel/e-nowshop-api-user).

Status: academic/study project, not production.

## Architecture

FastAPI application (`endpoints/metrics`: controller, service, repository) with dependency injection. It reads the shared PostgreSQL schema (models from `e-nowshop-models`) and returns aggregated data:

- `metrics`: total approved orders, total order value, total users, best-selling category
- `charts`: pie (sales by category, sales by state) and bar (sales by month)

## Tech stack

Python 3.8, FastAPI, SQLAlchemy, dependency-injector, Docker, Jenkins.

## Project structure

```
src/app.py, src/config.py
src/enowshop/endpoints/metrics/
src/enowshop/infrastructure/       DI container, database, repositories
cid/                               Kubernetes manifests
pog.excalidraw                     sketch
Dockerfile, Jenkinsfile
```

## How to run

The `Dockerfile` installs `requirements.txt` from a private package index and runs `python app.py` (uvicorn on port 8081):

```
docker build -t e-nowshop-api-metrics .
```

The database URL and other settings are read from environment variables in `src/config.py`. A PostgreSQL database with the e-nowshop schema is required.

## Endpoints

- `GET /metrics`

## Limitations

- The endpoint has no authentication check in the code.
- The best-selling category calculation fails if there are no sales.
- Image build depends on a private package index; no tests are included.
