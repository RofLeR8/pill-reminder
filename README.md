# Таблетница — MVP

PWA для одного человека на аккаунт: каталог лекарств, расписания и журнал приёмов синхронизируются через FastAPI. Web Push доставляется на каждое устройство, где пользователь отдельно включил уведомления.

Архитектурные решения и границы MVP: [ARCHITECTURE.md](./ARCHITECTURE.md).

## Что реализовано

- Регистрация и вход по email и паролю; сессия хранится в защищённой от JavaScript cookie.
- Лекарства: добавление, редактирование, архивирование, ежедневное расписание или выбранные дни, несколько времён и курс с датой начала/окончания.
- Поиск торговых названий через PharmControl, поиск регистрационных записей ГРЛС, ручное добавление и явная связь записи.
- Приёмы на сегодня и история; статусы «ожидает», «принято», «пропущено», «не подтверждено», исправление неподтверждённой записи.
- Откладывание с выбором интервала. Сервер отклоняет повторное напоминание, которое выйдет за конец даты приёма в часовом поясе аккаунта.
- Web Push, отдельная подписка устройства, переход из уведомления на конкретный приём и фоновый worker с outbox и повторными попытками доставки.
- Статус связанной записи ГРЛС обновляется при открытии списка, если предыдущая проверка была более 24 часов назад.
- Встроенный PWA Service Worker кэширует оболочку приложения; пользовательские данные требуют подключения к сети.

## Запуск через Docker Compose

Нужны Docker Desktop и Docker Compose. Скопируйте `.env.example` в `.env`, задайте свой JWT-секрет и VAPID-ключи, затем запустите:

```powershell
Copy-Item .env.example .env
docker compose up --build
```

Адреса: клиент — <http://localhost:5173>, API — <http://localhost:8000>, интерактивная документация — <http://localhost:8000/docs>. API применяет Alembic-миграции при старте; отдельный контейнер worker создаёт приёмы на следующие 30 дней, отправляет уведомления и закрывает прошедшие даты.

### Web Push ключи

Push требует пару VAPID-ключей. После установки backend зависимостей создайте ключи в папке `secrets`:

```powershell
Push-Location secrets
vapid --gen --applicationServerKey
Move-Item private_key.pem vapid_private.pem
Pop-Location
```

Скопируйте напечатанный application server key в `PILL_VAPID_PUBLIC_KEY`; PEM-файл закрытого ключа уже будет лежать по пути `secrets/vapid_private.pem`. Закрытый ключ не добавляйте в Git. Без этих ключей приложение работает, но включение push сообщит, что сервер не настроен.

В `.env` задайте как минимум:

```dotenv
PILL_JWT_SECRET_KEY=длинная-случайная-строка
PILL_VAPID_PUBLIC_KEY=публичный-base64url-ключ
PILL_VAPID_PRIVATE_KEY=/run/secrets/vapid_private.pem
PILL_VAPID_SUBJECT=mailto:you@example.com
PILL_POSTGRES_PASSWORD=длинный-пароль
```

`PILL_AUTH_COOKIE_SECURE` в Compose выключен для локального HTTP. Для размещения за HTTPS его нужно включить и настроить допустимый CORS origin под домен клиента.

На iPhone/iPad пользователь должен добавить сайт на главный экран, чтобы включить Web Push. Фактическую доставку нужно проверить на целевых браузерах и устройствах.

## Локальная разработка

Frontend:

```powershell
npm ci
npm run dev
```

API требует PostgreSQL. Его можно поднять командой `docker compose up -d db`, затем в отдельном терминале PowerShell:

```powershell
$env:PILL_DATABASE_URL = "postgresql+asyncpg://pill:pill@localhost:5432/pill"
$env:PILL_CORS_ORIGINS = '["http://localhost:5173"]'
Set-Location backend
pip install -e ".[dev]"
alembic upgrade head
uvicorn app.main:app --reload
```

В ещё одном терминале с теми же `PILL_DATABASE_URL` и `PILL_VAPID_*` переменными запустите worker:

```powershell
Set-Location backend
python -m app.worker
```

## Проверки

Backend тесты запускаются из папки `backend` командой `python -m pytest`. Frontend проверяется командами `npm run build` и `npm run lint`.

## Структура

- `src/` — React/TypeScript приложение и push Service Worker.
- `backend/app/api/` — FastAPI маршруты аутентификации, лекарств, ГРЛС, приёмов и push-подписок.
- `backend/app/models/` — SQLAlchemy модели аккаунта, препарата, графика, приёма и доставки уведомлений.
- `backend/app/worker.py` — планирование и доставка Web Push, закрытие просроченных приёмов.
- `backend/migrations/` — версия схемы Alembic.
- `docker-compose.yml` — PostgreSQL, API, worker и клиент.
