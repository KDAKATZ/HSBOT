# Устранение неполадок / Troubleshooting

## Быстрые команды

```bash
# Запуск бота
python HostMain.py

# Перезапуск через systemd
sudo systemctl restart shopbot

# Логи в реальном времени
sudo journalctl -u shopbot -f

# Проверить PostgreSQL
sudo systemctl status postgresql
psql -U postgres -c "SELECT count(*) FROM pg_stat_activity;"
```

---

## Бот не запускается

### Ошибка: HOST_TOKEN не задан
```
Откройте .env и убедитесь что есть:
HOST_TOKEN=1234567890:AABB...
```

### Ошибка: подключение к PostgreSQL
```bash
# Проверить что PostgreSQL запущен
sudo systemctl start postgresql

# Проверить параметры подключения в .env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=shopbot
DB_USER=postgres
DB_PASSWORD=yourpassword
```

### Ошибка: ADMINS пустой
```
Добавьте в .env:
ADMINS=ваш_telegram_id
```
Узнать свой ID можно у бота @userinfobot.

---

## Бот зависает / тормозит

### PostgreSQL: слишком много соединений
Симптом: `FATAL: remaining connection slots are reserved`

Текущая архитектура использует **один общий пул** на всё приложение.
Параметры пула (HostDatabase.py):
- `min_size=3` — минимум соединений
- `max_size=15` — максимум соединений

Если нужно больше магазинов, увеличьте `max_connections` в PostgreSQL:
```bash
# /etc/postgresql/*/main/postgresql.conf
max_connections = 100   # увеличить до 200-500

sudo systemctl restart postgresql
```

### Долгие запросы зависают
Включён таймаут `command_timeout=30` секунд — запросы автоматически прерываются.

Если запросы продолжают зависать, проверьте индексы в БД:
```sql
-- Подключитесь к вашей БД
\c shopbot

-- Проверьте медленные запросы
SELECT pid, now() - pg_stat_activity.query_start AS duration, query
FROM pg_stat_activity
WHERE state = 'active' AND (now() - query_start) > interval '5 seconds';

-- Завершить зависший запрос
SELECT pg_terminate_backend(pid) FROM pg_stat_activity
WHERE state = 'active' AND (now() - query_start) > interval '30 seconds';
```

---

## Перезапуск бота

### Вручную (Ctrl+C в терминале)
```bash
python HostMain.py
```
При остановке все магазины корректно завершаются.

### Через systemd (рекомендуется для продакшена)

Создайте файл `/etc/systemd/system/shopbot.service`:
```ini
[Unit]
Description=Shop Host Bot
After=network.target postgresql.service

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/path/to/bot
ExecStart=/path/to/.venv/bin/python HostMain.py
Restart=on-failure
RestartSec=5
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable shopbot
sudo systemctl start shopbot
sudo journalctl -u shopbot -f  # логи
```

---

## Управление магазинами

### Магазин не запустился после создания
```bash
# Перезапустите бота — при старте все сохранённые магазины
# автоматически поднимаются из БД
sudo systemctl restart shopbot
```

### Проверить запущенные магазины в БД
```sql
SELECT bot_username, schema_name, owner_id, created_at
FROM shops ORDER BY created_at DESC;
```

### Удалить зависший магазин вручную
```sql
-- Удалить запись из таблицы
DELETE FROM shops WHERE schema_name = 's_xxxxxxxx';

-- Удалить схему БД магазина
DROP SCHEMA IF EXISTS "s_xxxxxxxx" CASCADE;
```

---

## Управление администраторами

Через команды в хост-боте:
```
/addadmin 123456789     — добавить администратора
/removeadmin 123456789  — удалить администратора
/listadmins             — показать список
/admin                  — открыть панель → кнопка "Управление администраторами"
```

---

## Оптимизация PostgreSQL

Добавьте в `/etc/postgresql/*/main/postgresql.conf`:
```ini
# Кэш (рекомендуется 25% RAM)
shared_buffers = 256MB

# Память для сортировок
work_mem = 4MB

# Автовакуум — держит таблицы чистыми
autovacuum = on

# Логировать медленные запросы (>1 сек)
log_min_duration_statement = 1000
```

```bash
sudo systemctl reload postgresql
```

---

## Ошибки aiogram / Telegram API

### `TelegramRetryAfter` — бот спамит запросами
Встроенная задержка 0.1–0.3 сек между сообщениями при рассылке.
Если ошибка продолжается — увеличьте задержку в handlers.

### `Bot was blocked by the user`
Пользователь заблокировал бота — это нормально, ошибка логируется и игнорируется.

### `Message is not modified`
Попытка отредактировать сообщение на тот же текст — безопасная ошибка, можно игнорировать.

---

## Резервное копирование БД

```bash
# Создать дамп
pg_dump -U postgres shopbot > backup_$(date +%Y%m%d).sql

# Восстановить
psql -U postgres shopbot < backup_20240101.sql
```

Рекомендуется настроить ежедневный cron:
```bash
crontab -e
# Добавить:
0 3 * * * pg_dump -U postgres shopbot > /backups/shopbot_$(date +\%Y\%m\%d).sql
```
