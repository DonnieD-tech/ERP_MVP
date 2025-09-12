# 💾 ERP_MVP

ERP_MVP — это минимально жизнеспособный продукт (MVP) системы управления ресурсами предприятия (ERP),
разработанный в рамках обучения Python. Проект построен с использованием Django и Django REST Framework (DRF),
демонстрирует навыки создания веб-приложений с REST API для управления бизнес-данными.

## 📝 Описание проекта

ERP_MVP предоставляет базовую функциональность ERP-системы, такую как управление пользователями, группами, задачами и их оценкой,
а так же встречами и минималистичным интерактивным календарем. Проект включает простой WEB-интерфейс на базе HTML-шаблонов с использованием DTL,
админ-панель Django для управления данными и API для взаимодействия с внешними клиентами.

## 💡 Основные возможности:

Управление сущностями: пользователи, группы, задачи, оценки, встречи
REST API для CRUD-операций (создание, чтение, обновление, удаление).
Аутентификация пользователей (авторизация Django + JWT для API).
Админ-панель для управления данными.


## 📌 Требования

Python: 3.10+ (проект реализован на 3.12)

Django: 4.x+ (проект реализован на последней версии 5.2.6)

Django Rest Framework: последней доступной версии (указана в зависимостях)

База данных: PostgreSQL

Git: Для клонирования репозитория.

.env файл с переменными окружения

Зависимости:

asgiref==3.9.1

colorama==0.4.6

Django==5.2.6

djangorestframework==3.16.1

djangorestframework_simplejwt==5.5.1

dotenv==0.9.9

iniconfig==2.1.0

packaging==25.0

pluggy==1.6.0

psycopg2-binary==2.9.10

Pygments==2.19.2

PyJWT==2.10.1

pytest==8.4.2

pytest-django==4.11.1

python-dotenv==1.1.1

rest-framework-simplejwt==0.0.2

sqlparse==0.5.3

ruff==0.13.0

tzdata==2025.2


## 🛠️ Установка

**1. Клонируйте репозиторий (если доступен на GitHub):**
```bash
git clone https://github.com/DonnieD-tech/ERP_MVP.git
cd ERP_MVP
```

**3. Создайте виртуальное окружение:**
```bash
python -m venv venv
source .venv/bin/activate  # Linux/Mac
.venv\Scripts\activate     # Windows
```

**5. Установите зависимости:**
```bash
pip install -r requirements.txt
```

**6. Создать и отредактировать файл .env, указав свои настройки (секретный ключ, БД и др.)**

**7. Настройте базу данных:**

Создайте базу данных и обновите settings.py:
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'erp_mvp_db',
        'USER': 'your_username',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

**8. Применить миграции**
```bash
python manage.py migrate
```

**9. Создать суперюзера**
```bash
python manage.py createsuperuser
```

**10. Запустить сервер разработки**
```bash
python manage.py runserver
```

**Проект будет доступен по адресу: **

http://127.0.0.1:8000/.

**Админ-панель:**

Перейдите по адресу http://127.0.0.1:8000/admin/ и войдите с данными суперпользователя.

**API:**

API доступно по адресу http://127.0.0.1:8000/api/ (уточните префикс).


## 🐳 Запуск в Docker

1. Загрузить файлы docker-compose.yml, Dockerfile, перекачать файлы .env.example, ERP_MVP/settings.py (обновлены).
2. Выполнить команду для создания контейнера:
   ```bash
   docker compose build
   ```
3. Выполнить команду для применения миграций:
    ```bash
   docker compose run web python manage.py migrate
   ```
4. Выполнить команду для создания суперпользователя:
    ```bash
   docker compose run web python manage.py createsuperuser
   ```
   (указано для примера):
   
   email: admin@list.ru   
   password: 1234

6. Перезапустить контейнер - остановить, а после выполнить команду:
     ```bash
   docker compose up
   ```
7. Перейти по адресу:
   ```bash
   http://localhost:8000/
   ```

   
## 📁 Структура проекта
```
ERP_MVP/
├── manage.py
├── requirements.txt
├── .env.example
├── pyproject.toml
├── pytest.ini
├── ERP_MVP/            # основной модуль проекта
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── users/
├── tasks/
├── teams/
├── meetings/
├── evaluations/
└── calendar_app/
```

## 🕹️ Тестирование
```
pytest -v     #обычное тестирование (расширенное описание)
pytest --cov    #измерение покрытия
```

## 📡 Примеры API-запросов

#### 🔑 Аутентификация
**Получение токена:**
```
POST /api/token/
{
  "email": "test@example.com",
  "password": "supersecret123"
}
```
**Обновление токена:**
```
POST /api/token/refresh/
{
  "refresh": "<refresh_token>"
}
```

#### 👤 Пользователи

**Регистрация:**
```
POST /api/users/register/
{
  "email": "test@example.com",
  "first_name": "John",
  "last_name": "Dow",
  "password": "supersecret123"
}
```

**Текущий пользователь:**
```
Authorization: Bearer <access_token>

GET /api/users/me/
```

**Список пользователей:**
```
Authorization: Bearer <access_token>

GET /api/users/
```

**Детали пользователя:**
```
Authorization: Bearer <access_token>

GET /api/users/<id>/
```

**Обновление текущего пользователя:**
```
Authorization: Bearer <access_token>

PATCH /api/users/me/
{
  "first_name": "Leo",
  "last_name": "Henderson"
}
```


#### 👥 Команды

**Создание команды:**
```
Authorization: Bearer <access_token>

POST /api/teams/
{
  "name": "Backend Team",
}
```

**Просмотр информации о команде:**
```
Authorization: Bearer <access_token>

GET /api/teams/<id>/
```

**Присоединение к команде по коду**
```
Authorization: Bearer <access_token>

POST /api/teams/join/
{
  "invite_code": "<invite_code>"
}
```

#### ✅ Задачи

**Список задач:**
```
Authorization: Bearer <access_token>

GET /api/tasks/
```

**Создание задачи (только менеджер):**
```
Authorization: Bearer <access_token>

POST /api/tasks/
{
  "title": "New Task",
  "description": "Do something important",
  "deadline": "2025-01-01T12:00:00Z",
  "assignee": 2,
  "team": 1
}
```

**Детали задачи:**
```
Authorization: Bearer <access_token>

GET /api/tasks/<id>/
```

**Обновить задачу (только менеджер):**
```
Authorization: Bearer <access_token>

PATCH /api/tasks/<id>/
{
  "status": "in_progress",
  "assignee": 7
}
```

**Удалить задачу (только менеджер):**
```
Authorization: Bearer <access_token>

DELETE /api/tasks/1/
```

#### ✏️ Комментарии:

**Список комментариев к задаче:**
```
Authorization: Bearer <access_token>

GET /api/tasks/<task_id>/comments/
```

**Добавить комментарий (менеджер или исполнитель):**
```
Authorization: Bearer <access_token>

POST /api/tasks/<task_id>/comments/

{
  "content": "Я взял задачу в работу"
}
```

**Детали комментария:**
```
Authorization: Bearer <access_token>

GET /api/tasks/<task_id>/comments/<comment_id>/
```

**Обновить комментарий:**
```
Authorization: Bearer <access_token>

PATCH /api/tasks/<task_id>/comments/<comment_id>/
{
  "content": "Исправил баг, проверяй"
}
```

**Удалить комментарий:**
```
Authorization: Bearer <access_token>

DELETE /api/tasks/<task_id>/comments/<comment_id>/
```


#### 📅 Встречи

**Получить список встреч:**
```
Authorization: Bearer <access_token>

GET /api/meetings/
```

**Создать встречу (только менеджер):**
```
Authorization: Bearer <access_token>

POST /api/meetings/

{
  "title": "Совещание по проекту",
  "description": "Обсудим дедлайны и задачи",
  "start_time": "2025-09-10T14:00:00Z",
  "end_time": "2025-09-10T15:00:00Z",
  "participants": [2, 3]
}
```

**Детали встречи:**
```
Authorization: Bearer <access_token>

GET /api/meetings/<id>/
```

**Удаление встречи (только менеджер):**
```
Authorization: Bearer <access_token>

DELETE /api/meetings/<id>/
```



#### ⭐ Оценки

**Создание оценки:**
```
Authorization: Bearer <access_token>

POST /api/evaluations/
{
  "task": 1,
  "user": 2,
  "score": 5,
  "comment": "Отличная работа"
}
```

**Список всех оценок:**
```
Authorization: Bearer <access_token>

GET api/evaluations/
```

**Оценка по конкретной задаче:**
```
Authorization: Bearer <access_token>

GET api/evaluations/task/<id>/
```

**Средняя оценка пользователя за период:**
```
Authorization: Bearer <access_token>

GET api/evaluations/user/<user_id>/average/?start=<date YYYY-MM-DD>&end=<date YYYY-MM-DD>
```


## 👥 Авторы

**DonnieD-tech** — разработка и поддержка проекта
