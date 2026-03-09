# 🤖 Telegram Bot Shop System

Система хостинга Telegram-магазинов. Позволяет пользователям создавать собственные магазины через хост-бота.

## 📁 Структура проекта

```
ROBOT/
├── HostMain.py          # Точка входа хост-бота
├── HostConfig.py        # Токен и список администраторов
├── HostDatabase.py      # Работа с PostgreSQL (хост-бот)
├── HostHandlers.py      # Обработчики команд хост-бота
├── HostKeyboards.py     # Клавиатуры хост-бота
├── HostStates.py        # FSM-состояния хост-бота
├── SpamWorker.py        # Воркер рассылки
├── setup.py             # ⭐ Скрипт установки
├── requirements.txt     # Зависимости Python
└── SHOP/
    ├── main.py          # Точка входа магазина
    ├── config.py        # Настройки магазина
    ├── database.py      # Работа с PostgreSQL (магазин)
    ├── handlers.py      # Обработчики магазина
    ├── keyboards.py     # Клавиатуры магазина
    └── states.py        # FSM-состояния магазина
```

## 🚀 Установка

### 1. Требования
- Python 3.11+
- PostgreSQL 14+
- Бот, созданный в @BotFather
- Токен CryptoBot (для приёма платежей)

### 2. Установка зависимостей

```bash
pip install -r requirements.txt
```

### 3. Настройка (интерактивно)

```bash
python setup.py
```

Скрипт спросит:
- **HOST_TOKEN** — токен хост-бота из @BotFather
- **Admin ID** — ваш Telegram ID (узнайте у @userinfobot)
- **CRYPTO_TOKEN** — токен из @CryptoBot
- **Параметры PostgreSQL** — пользователь, пароль, база данных

### 4. Создание базы данных PostgreSQL

```sql
CREATE DATABASE your_db_name;
```

### 5. Запуск

```bash
python HostMain.py
```

## ⚙️ Ручная настройка (без setup.py)

Если хотите настроить вручную, отредактируйте:

**HostConfig.py:**
```python
HOST_TOKEN = "ваш_токен_от_botfather"
CRYPTO_TOKEN = "ваш_токен_cryptobot"
ADMINS = [ваш_telegram_id]
```

**HostDatabase.py** и **SHOP/database.py** — параметры PostgreSQL:
```python
DB_CONFIG = dict(
    user='postgres',
    password='ваш_пароль',
    database='название_бд',
    host='localhost')
```

## 🔧 Возможности

### Хост-бот
- ✅ Создание новых магазинов
- ✅ Управление своими магазинами
- ✅ Вывод баланса
- ✅ Рассылка пользователям хост-бота
- ✅ Рассылка по всем магазинам (через медиа: фото, видео, документы)
- ✅ Админ-панель (статистика, управление магазинами, изменение комиссии)

### Магазин
- ✅ Категории и товары
- ✅ Пополнение баланса через CryptoBot
- ✅ Промокоды (скидки, пополнение)
- ✅ Реферальная система
- ✅ Рассылка пользователям
- ✅ Полная админ-панель

## 🛠 Docker (опционально)

```bash
docker-compose up -d
```

## ❓ Возможные проблемы

| Ошибка | Решение |
|--------|---------|
| `asyncpg.InvalidCatalogNameError` | Создайте базу данных PostgreSQL |
| `aiogram.exceptions.TelegramUnauthorizedError` | Проверьте HOST_TOKEN в HostConfig.py |
| `Cannot connect to host` | Проверьте что PostgreSQL запущен |
