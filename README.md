# Laravel Posts API

A small Laravel API for CRUD operations on `Post` records using SQLite. Public endpoints (no auth).

## Requirements

- PHP 8.1+
- Composer
- SQLite

## Setup

```bash
composer install
cp .env.example .env
php artisan key:generate

touch database/database.sqlite
php artisan migrate
php artisan serve
```

The API will be available at `http://localhost:8000`.

## API Endpoints (curl)

### Create a post

```bash
curl -X POST http://localhost:8000/api/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"First post","description":"Hello world"}'
```

### List posts

```bash
curl http://localhost:8000/api/posts
```

### Get a single post

```bash
curl http://localhost:8000/api/posts/1
```

### Update a post

```bash
curl -X PUT http://localhost:8000/api/posts/1 \
  -H "Content-Type: application/json" \
  -d '{"title":"Updated","description":"Updated text"}'
```

### Delete a post

```bash
curl -X DELETE http://localhost:8000/api/posts/1
```
