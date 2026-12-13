<div align="center">

# Mesto Full-stack

**Фотолента с личными профилями, регистрацией, карточками и лайками — frontend на React и API на Cloudflare Workers.**

![React](https://img.shields.io/badge/React-18-087EA4?logo=react&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)
![D1](https://img.shields.io/badge/Database-D1-F38020?logo=cloudflare&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

[Открыть приложение](https://goldlexx.github.io/react-mesto-api-full/) · [API](#rest-api) · [Frontend](frontend/) · [Backend](backend/)

</div>

![Экран входа Mesto](screenshots/local-home.jpg)

## О проекте

Mesto Full-stack — приложение для публикации фотографий мест. Пользователь создаёт учётную запись, редактирует профиль, добавляет карточки по ссылке на изображение, ставит лайки и удаляет собственные публикации.

Проект объединяет React-клиент и собственный REST API. Production API работает на Cloudflare Workers и хранит пользователей, карточки и лайки в отдельной базе D1. В backend также сохранена предыдущая реализация на Express/MongoDB для локальной разработки и истории проекта.

## Возможности

- Регистрация и вход по email и паролю.
- JWT-аутентификация и защищённые маршруты.
- Редактирование имени, описания и аватара.
- Создание карточки по названию и HTTP(S)-ссылке на изображение.
- Общая лента карточек.
- Просмотр фотографий в увеличенном виде.
- Добавление и снятие лайков.
- Удаление только собственной карточки.
- Хранение коллекции пользователя в базе данных.

Изображения хранятся на внешнем хостинге: API сохраняет URL и не загружает файлы.

## Архитектура

```mermaid
flowchart LR
    Browser[React frontend] -->|HTTPS + Bearer JWT| Worker[Cloudflare Worker]
    Worker --> D1[(Cloudflare D1)]
    Browser -->|Image URL| Host[Image hosting]
```

| Часть | Назначение |
| --- | --- |
| [`frontend/`](frontend/) | React 18, React Router, формы и интерфейс фотоленты |
| [`backend/worker.js`](backend/worker.js) | Production REST API на Cloudflare Workers |
| [`backend/migrations/`](backend/migrations/) | SQL-миграции схемы D1 |
| [`backend/app.js`](backend/app.js) | Сохранённая legacy-реализация на Express |
| [`backend/README.md`](backend/README.md) | Детали настройки Worker, D1 и legacy API |

Пароли в production Worker хешируются с помощью PBKDF2 через Web Crypto. JWT подписывается секретом `JWT_SECRET`, который хранится в настройках Cloudflare, а не в репозитории.

## REST API

Production API: `https://mesto-api.rustik-yuldashev.workers.dev`.

| Метод | Маршрут | Назначение |
| --- | --- | --- |
| `POST` | `/signup` | Регистрация |
| `POST` | `/signin` | Вход и получение JWT |
| `GET` | `/users`, `/users/me`, `/users/:id` | Чтение профилей |
| `PATCH` | `/users/me`, `/users/me/avatar` | Изменение профиля и аватара |
| `GET`, `POST` | `/cards` | Просмотр и создание карточек |
| `DELETE` | `/cards/:cardId` | Удаление карточки владельцем |
| `PUT`, `DELETE` | `/cards/:cardId/likes` | Поставить или снять лайк |

Защищённые маршруты требуют заголовок `Authorization: Bearer <JWT>`.

## Локальная разработка

### Frontend

```sh
cd frontend
npm ci
npm start
```

Клиент запускается через Create React App. Адрес API можно задать в `frontend/.env.local` переменной `REACT_APP_API_BASE_URL`.

### Backend — Cloudflare Worker

```sh
cd backend
npm ci
```

Создайте локальный `.dev.vars` и задайте тестовый секрет:

```env
JWT_SECRET=use-a-long-random-local-value
```

Примените миграции к локальной D1 и запустите Worker:

```sh
npx wrangler d1 migrations apply mesto-api-db --local
npm run cf:dev
```

Для production-обслуживания секрет задаётся через Wrangler secret management. Не коммитьте `.dev.vars`, токены и ключи.

## Тестирование

В `frontend/`:

```sh
npm test -- --watchAll=false
npm run build
```

В `backend/`:

```sh
npm test
npm run lint
```

Интеграционные тесты legacy Express/MongoDB могут очищать выбранную базу. Для них используйте только отдельную одноразовую базу с именем, оканчивающимся на `_test`; никогда не указывайте production URI.

## Лицензия

В манифесте backend указана лицензия ISC.
