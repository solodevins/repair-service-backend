# Backend сервиса ремонта техники

Backend проекта «Сервис ремонта техники» — REST API на FastAPI с базой данных PostgreSQL/PostGIS.

- **Frontend:** [github.com/solodevins/repair-service](https://github.com/solodevins/repair-service)
- **Сайт:** [solodevins.github.io/repair-service](https://solodevins.github.io/repair-service/)
- **Документация API (Swagger UI):** [solodevins.github.io/repair-service-backend](https://solodevins.github.io/repair-service-backend/)
- **Docker-образ API:** `ghcr.io/solodevins/repair-service-backend:latest`

## Запуск через Docker Compose

Установите Docker Engine и Docker Compose. В корне репозитория выполните:

```bash
docker compose up --build -d
```

API будет доступен на порту `8000`:

- Swagger UI: `http://localhost:8000/docs`
- Проверка состояния: `http://localhost:8000/health`

По умолчанию API разрешает запросы с любых источников (`CORS_ORIGINS=*`). Для настройки доступа создайте файл `.env` и перечислите разрешённые источники через запятую. Например:

```env
CORS_ORIGINS=https://solodevins.github.io
```

Чтобы подключаться к API из браузера на хост-компьютере, укажите origin страницы frontend и убедитесь, что порт `8000` доступен по сети. Для опубликованного сайта GitHub Pages используйте HTTPS-адрес API: браузеры блокируют запросы с HTTPS-страницы к API по обычному HTTP.

## Запуск без Docker

Установите зависимости Python и настройте переменную `DATABASE_URL` для PostgreSQL:

```bash
python -m pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

## Тесты

Запустите backend-тесты командой:

```bash
python -m pytest
```

GitHub Actions автоматически запускает тесты и проверку сборки документации для Pull Request. При отправке изменений в ветку `main` workflow публикует Docker-образ в GHCR и сайт документации в GitHub Pages. Чтобы загрузить опубликованный образ:

```bash
docker pull ghcr.io/solodevins/repair-service-backend:latest
```
