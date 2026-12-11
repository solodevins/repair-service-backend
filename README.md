# Repair Service Backend

Frontend: https://github.com/solodevins/repair-service  
Сайт: https://solodevins.github.io/repair-service/  
Docker image: `ghcr.io/solodevins/repair-service-backend:latest`
FastAPI backend for the Repair Service application. Data is stored in PostgreSQL/PostGIS.

## Run with Docker Compose

Install Docker Engine and Docker Compose, then run in this repository:

```bash
docker compose up --build -d
```

The API listens on port `8000`; Swagger UI is at `http://localhost:8000/docs`, and health check is at `http://localhost:8000/health`.

Set `CORS_ORIGINS` in `.env` to the exact frontend origin(s), comma-separated. Example:

```env
CORS_ORIGINS=https://solodevins.github.io
```

For local VM access, include the browser page origin and make sure port `8000` is reachable from the host. GitHub Pages is HTTPS, so a plain HTTP API may be blocked by browsers as mixed content; use an HTTPS API endpoint for the hosted frontend.

## Run without Docker

Install Python dependencies and provide a PostgreSQL `DATABASE_URL`:

```bash
python -m pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

## Tests

```bash
python -m pytest
```

GitHub Actions runs tests on pull requests and publishes a GHCR image on pushes to `main`:

```bash
docker pull ghcr.io/solodevins/repair-service-backend:latest
```


