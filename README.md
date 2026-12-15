# Backend сервиса ремонта техники

Backend проекта «Сервис ремонта техники» — REST API на FastAPI с поддержкой PostgreSQL/PostGIS и SQLite.

- **Frontend:** [github.com/solodevins/repair-service](https://github.com/solodevins/repair-service)
- **Сайт:** [solodevins.github.io/repair-service](https://solodevins.github.io/repair-service/)
- **Документация API (Swagger UI):** [solodevins.github.io/repair-service-backend](https://solodevins.github.io/repair-service-backend/)
- **Docker-образ API:** `ghcr.io/solodevins/repair-service-backend:latest`

## Быстрый запуск для проверки ЛР7

Запустите Docker Desktop на Windows или Docker Engine на Linux. Если старый контейнер API занимает порт 8000, остановите его. В PowerShell или терминале выполните:

```bash
docker run --pull=always -d -p 127.0.0.1:8000:8000 ghcr.io/solodevins/repair-service-backend:latest
```

Docker скачает свежий образ из GitHub Container Registry. API использует SQLite и автоматически создаёт таблицы при старте. Данные хранятся внутри контейнера до его удаления.

1. Откройте [список клиентов](http://localhost:8000/api/clients/). На чистой базе ожидается ответ `200 OK` с телом `[]`.
2. Откройте [интерфейс на GitHub Pages](https://solodevins.github.io/repair-service/).
3. В **Настройки API** укажите `http://localhost:8000` и нажмите **Сохранить и подключить**.
4. Создайте тестового клиента и обновите страницу. Клиент должен остаться в списке.

Локальные [Swagger UI](http://localhost:8000/docs) и [проверка состояния API](http://localhost:8000/health) доступны на том же порту.

## Запуск через Docker Compose с PostgreSQL

Из корня клонированного backend-репозитория выполните:

```bash
docker compose up --build -d
```

Compose запускает PostgreSQL/PostGIS и API. API создаёт отсутствующие таблицы при старте. PostgreSQL хранит данные в томе Docker.

По умолчанию API разрешает запросы из браузера с любых источников. В Compose можно задать список разрешённых источников в файле `.env` через переменную `CORS_ORIGINS`, например `CORS_ORIGINS=https://solodevins.github.io`.


## Запуск без Docker

Установите зависимости Python. По умолчанию используется SQLite. Для подключения к PostgreSQL задайте `DATABASE_URL`.

```bash
python -m pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

## Тесты

Запустите backend-тесты командой:

```bash
python -m pytest
```
