# Каталог магазина API

REST API интернет-магазина на FastAPI: каталог товаров с фильтрами, пользователи с ролями, заказы, фоновые задачи и GraphQL

[![Tests](https://github.com/magmen3/python-project/actions/workflows/tests.yml/badge.svg)](https://github.com/magmen3/python-project/actions/workflows/tests.yml)

**Публичный адрес:** появится после деплоя (документация: `<адрес>/docs`)

## Из чего собрано

FastAPI, Pydantic, SQLAlchemy 2, PostgreSQL в Docker или SQLite при локальной работе, JWT на python-jose, passlib и bcrypt, slowapi, Celery вместе с Redis, GraphQL через strawberry, pytest, Docker Compose, GitHub Actions

## Функционал

- Каталог умеет фильтровать по категории и цене, искать и разбивать на страницы; править каталог разрешено только админу
- Регистрация и авторизация по OAuth2 и JWT, есть роли `user` и `admin`, на вход даётся 5 попыток в минуту
- Заказы связывают пользователя со многими заказами, а заказы со многими товарами
- Celery в фоне отправляет чек по заказу, статус задачи доступен для проверки
- GraphQL живёт на `/graphql`
- Swagger UI открывается на `/docs`, ReDoc на `/redoc`

## Старт в Docker

Потребуется запущенный Docker Desktop

```bash
docker compose up --build
```

Поднимаются четыре сервиса: `app` (API), `worker` (Celery), `db` (PostgreSQL) и `redis`
Параметры хранятся в `.env.docker`, внутри адреса ссылаются на сервисы `db` и `redis`

- API: http://localhost:8000/docs
- Проверка: http://localhost:8000/health отдаёт `{"status": "ok", "database": "postgresql"}`
- Админ: `admin@example.com` / `admin12345`

## Старт без Docker

```bash
python -m venv .venv
.venv\Scripts\activate            # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload     # база SQLite shop.db создаётся автоматически
```

Чтобы заработали фоновые задачи, поднимите Redis и воркер

```bash
docker compose up -d redis
celery -A app.celery_app worker --pool=solo --loglevel=info    # на Windows обязателен --pool=solo
```

## Тесты

```bash
pytest -v
```

Тесты гоняются на временной SQLite и Celery в памяти, внешние сервисы не нужны
Любой push в `main` запускает их в GitHub Actions по `.github/workflows/tests.yml`

## Эндпоинты

| Метод | Путь | Доступ | Что делает |
|---|---|---|---|
| POST | `/auth/register` | все | Регистрация (409 если email занят) |
| POST | `/auth/login` | все | Вход и выдача JWT (не более 5 попыток в минуту) |
| GET | `/auth/me` | вошедший | Текущий пользователь |
| GET | `/products` | все | Список с параметрами `category`, `min_price`, `max_price`, `search`, `skip`, `limit` |
| GET | `/products/{id}` | все | Один товар |
| GET | `/products/{id}/orders` | все | Заказы с этим товаром |
| POST / PATCH / DELETE | `/products`, `/products/{id}` | admin | Правка каталога |
| GET | `/users` | admin | Список пользователей |
| GET | `/users/{id}`, `/users/{id}/orders` | владелец или admin | Профиль и заказы |
| DELETE | `/users/{id}` | admin | Удаление пользователя вместе с заказами |
| POST | `/orders` | вошедший | Оформление заказа |
| GET | `/orders/{id}` | владелец или admin | Заказ с товарами |
| POST | `/orders/{id}/send-receipt` | владелец или admin | Фоновая отправка чека (202 и task_id) |
| GET | `/tasks/{task_id}` | вошедший | Статус задачи: PENDING, STARTED или SUCCESS |
| GET/POST | `/graphql` | все | GraphQL, в браузере открывается GraphiQL |
| GET | `/health` | все | Проверка работы и подключения к базе |

## Как устроен проект

```
app/
  main.py            приложение, CORS, ограничение частоты, /health
  config.py          настройки из переменных окружения
  database.py        подключение к базе (SQLAlchemy)
  models.py          модели User, Order, Product и связи
  schemas.py         модели Pydantic
  security.py        хэширование паролей и JWT
  dependencies.py    get_current_user, require_role
  celery_app.py      Celery; tasks.py — фоновые задачи
  graphql_api.py     GraphQL-схема
  routers/           auth, products, users, orders, tasks
tests/               pytest
Dockerfile, docker-compose.yml, .env.docker
.github/workflows/tests.yml
```