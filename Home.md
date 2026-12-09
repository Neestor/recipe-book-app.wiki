# Recipe Book

Модульний вебдодаток **«Recipe book»** (книга рецептів) на базі мікрофронтендного підходу з клієнтською частиною на Vanilla JS та бекендом на Django.

## Архітектура та стек

* **Frontend:** HTML, CSS, модульний Vanilla JS (`shell.js`, `recipe-form.js`, `recipe-list.js`, `search-module.js`, `websocket.js`), локальний сервер (`npx serve .`), WebSocket-сервер (`server.js` на Node.js).
* **Backend:** Python, Poetry, Django (`config`, додаток `apps.recipes`), SQLite (`db.sqlite3`), Django Admin.

## Моделі бази даних

| Модель | Основні поля | Опис |
| :--- | :--- | :--- |
| `Category` | `title` | Категорії рецептів |
| `Recipe` | `title`, `ingredients`, `instructions`, `category`, `created_at` | Рецепти з прив'язкою до категорії та індексом по назві |

## API та функціонал

* `GET /api/recipes/` — отримання списку рецептів із БД.
* `POST /api/recipes/` — створення та збереження нового рецепта у SQLite.
* `/admin/` — керування категоріями й рецептами через Django Admin.
* Синхронізація подій у реальному часі через WebSocket (`server.js`).

## Автор та статус роботи

* **Студент / група:** Дмитро Жаріков, ІТУ-23-2
* **Поточний стан:** Реалізовано фронтенд, Django-бекенд, моделі `Category` та `Recipe`, міграції та базові ендпоінти `/api/recipes/`.