# Kittygram

Социальная сеть для любителей котиков. Пользователи могут регистрироваться,
публиковать фотографии своих котов с указанием породы, цвета, года рождения
и достижений, а также просматривать котов других пользователей.

Проект упакован в Docker-контейнеры (backend, frontend, gateway, PostgreSQL)
и автоматически собирается, тестируется и публикуется на DockerHub через
GitHub Actions.

## Стек технологий

- Python 3.9
- Django 3.2
- Django REST Framework 3.12
- Djoser (аутентификация по токенам)
- PostgreSQL 13
- React 17
- Nginx 1.22
- Gunicorn 20
- Docker, Docker Compose
- GitHub Actions

## Архитектура контейнеров

- `db` — PostgreSQL 13.
- `backend` — Django + Gunicorn, отдаёт API на порту 9000.
- `frontend` — собирает React-приложение и копирует статику в общий volume.
- `gateway` — Nginx, проксирует `/api/` и `/admin/` на backend, отдаёт
  собранную статику и медиафайлы пользователей.

## Локальный запуск

1. Клонировать репозиторий:

   ```bash
   git clone git@github.com:pxleblank/kittygram-final-ad.git
   cd kittygram-final-ad
   ```

2. Создать в корне файл `.env` по образцу `.env.example`. Замените значение `SECRET_KEY` на постоянный случайный ключ для этого окружения. Docker Compose читает его из `.env`. При прямом запуске Django задайте ключ в окружении процесса. Без него каждый процесс создаёт временный ключ и при перезапуске подписи сеансов меняются.

   ```env
   POSTGRES_DB=kittygram
   POSTGRES_USER=kittygram_user
   POSTGRES_PASSWORD=kittygram_password
   DB_HOST=db
   DB_PORT=5432

   USE_POSTGRES=True
   SECRET_KEY=your-secret-key
   DEBUG=False
   ALLOWED_HOSTS=127.0.0.1,localhost
   ```

3. Поднять контейнеры:

   ```bash
   docker compose up -d --build
   ```

4. Применить миграции и собрать статику:

   ```bash
   docker compose exec backend python manage.py migrate
   docker compose exec backend python manage.py collectstatic --no-input
   ```

5. Открыть в браузере http://localhost:9000.

## Запуск из готовых образов с DockerHub

В корне есть `docker-compose.production.yml` — он использует уже собранные
образы `paleblank/kittygram_backend`, `paleblank/kittygram_frontend`,
`paleblank/kittygram_gateway` без локальной сборки:

```bash
docker compose -f docker-compose.production.yml up -d
```

## CI/CD

При пуше в любую ветку GitHub Actions запускает:

- линтер `ruff` для backend;
- тесты Django (`python manage.py test`) с PostgreSQL-сервисом;
- тесты фронтенда (`npm test`).

При пуше в `main` дополнительно:

- собирает и публикует на DockerHub образы `kittygram_backend`,
  `kittygram_frontend`, `kittygram_gateway`;
- отправляет уведомление в Telegram об успешном завершении.

Для работы CI/CD в репозитории должны быть настроены GitHub Secrets:
`DOCKER_USERNAME`, `DOCKER_PASSWORD`, `TELEGRAM_TO`, `TELEGRAM_TOKEN`.

## Локальные тесты

```bash
python -m venv venv
source venv/bin/activate    # или venv\Scripts\activate на Windows
pip install -r backend/requirements.txt
pip install pyyaml requests
pytest
```

## Автор

Иван (pxleblank).
