# Laravel + Vue CRUD

SPA-справочник категорий: REST API на Laravel и интерфейс на Vue 2 с роутингом и Axios. Демонстрирует связку Laravel + Vue без инерции и лишних зависимостей.

**Стек:** PHP 7.3+/8.0, Laravel 8, MySQL, Vue 2, Vue Router 3, Axios, Laravel Mix.

## Что внутри

- REST API для категорий: список, создание, просмотр, редактирование, удаление.
- SPA-роутинг: главная и раздел категорий.
- Компоненты `List`, `Add`, `Edit` для CRUD-сценариев.
- Laravel Mix для сборки фронтенда.
- Миграции и модель `Category` с полями `title` и `desc`.

## Запуск

```bash
composer install
cp .env.example .env
php artisan key:generate
```

Создайте базу данных и пропишите подключение в `.env` (`DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`), затем:

```bash
php artisan migrate
npm install
npm run dev
php artisan serve
```

Приложение откроется на `http://127.0.0.1:8000`.

Для production-сборки фронтенда:

```bash
npm run production
```

## API

```text
GET    /api/category
POST   /api/category
GET    /api/category/{id}
PUT    /api/category/{id}
DELETE /api/category/{id}
```

Поля категории: `title`, `desc`.

## Структура

```text
app/Http/Controllers/CategoryController.php  # CRUD API
app/Models/Category.php
resources/js/components/                     # Vue-компоненты
resources/js/routes.js                       # роутинг SPA
routes/api.php
```

## Примечание

Проект учебный: авторизация, пагинация и валидация входных данных не добавлялись, чтобы оставить фокус на связке Laravel + Vue.
