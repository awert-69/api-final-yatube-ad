# API для Yatube

REST API для социальной сети Yatube.  
Проект позволяет получать и изменять публикации, комментарии, группы и подписки пользователей.

## Что умеет API

- Публикации: просмотр, создание, редактирование, удаление.
- Комментарии: просмотр, создание, редактирование, удаление.
- Группы: только чтение.
- Подписки (`follow`): просмотр своих подписок, подписка на авторов, поиск по `username`.
- Аутентификация: JWT-токены (`djoser` + `simplejwt`).

## Технологии

- Python 3.8+
- Django 3.2
- Django REST Framework
- Djoser
- Simple JWT

## Запуск проекта локально

1. Клонировать репозиторий:

```bash
git clone https://github.com/pro100oks/api_final_yatube_ad.git
cd api-final-yatube-ad
```

2. Создать и активировать виртуальное окружение:

```bash
python -m venv venv
```

Windows (PowerShell):

```bash
.\venv\Scripts\Activate.ps1
```

Linux/macOS:

```bash
source venv/bin/activate
```

3. Установить зависимости:

```bash
pip install -r requirements.txt
```

4. Применить миграции:

```bash
python yatube_api/manage.py migrate
```

5. Запустить сервер:

```bash
python yatube_api/manage.py runserver
```

Документация API доступна по адресу: `http://127.0.0.1:8000/redoc/`.

## Доступ к API

- Неаутентифицированные пользователи: только чтение (`GET`, `HEAD`, `OPTIONS`).
- Исключение: эндпоинт `/api/v1/follow/` доступен только авторизованным пользователям.
- Авторизованные пользователи могут редактировать и удалять только свой контент.

## Примеры запросов

### JWT

Получить токен:

```http
POST /api/v1/jwt/create/
Content-Type: application/json

{
  "username": "user",
  "password": "password"
}
```

### Публикации

Получить список постов:

```http
GET /api/v1/posts/
```

С пагинацией:

```http
GET /api/v1/posts/?limit=10&offset=0
```

Создать пост:

```http
POST /api/v1/posts/
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "text": "Новый пост",
  "group": 1
}
```

### Комментарии

Получить комментарии поста:

```http
GET /api/v1/posts/{post_id}/comments/
```

Создать комментарий:

```http
POST /api/v1/posts/{post_id}/comments/
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "text": "Комментарий"
}
```

### Подписки

Получить свои подписки:

```http
GET /api/v1/follow/
Authorization: Bearer <access_token>
```

Поиск по подпискам:

```http
GET /api/v1/follow/?search=author_username
Authorization: Bearer <access_token>
```

Подписаться на автора:

```http
POST /api/v1/follow/
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "following": "author_username"
}
```
