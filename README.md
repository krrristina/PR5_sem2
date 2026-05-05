# Практическая работа №5 (семестр 2)

## Выполнила: Сорокина К.С., ЭФМО-01-25

## Тема: Реализация HTTPS (TLS-сертификаты). Защита от SQL-инъекций

### Цель:

Научиться включать защищённый транспорт (HTTPS) и устранять уязвимости SQL-инъекций, используя корректные методы работы с базой данных.

## Технологии

- **Go** — язык реализации
- **NGINX** — TLS-терминатор (reverse proxy)
- **PostgreSQL** — база данных для хранения задач
- **Docker Compose** — запуск всего стенда
- **openssl** — генерация самоподписанного сертификата

## Структура проекта

```
PR5_sem2/
├── go.mod
├── go.sum
├── vendor/
├── proto/
├── shared/
│   ├── logger/
│   └── middleware/
├── services/
│   ├── auth/
│   │   ├── cmd/auth/main.go
│   │   └── internal/grpc/server.go
│   └── tasks/
│       ├── cmd/tasks/main.go
│       ├── internal/
│       │   ├── handler.go       ← обработчики HTTP
│       │   └── repository.go   ← слой работы с БД
│       └── Dockerfile
└── deploy/
    └── tls/
        ├── nginx.conf           ← конфигурация NGINX
        ├── cert.pem             ← сертификат (в .gitignore)
        ├── key.pem              ← приватный ключ (в .gitignore)
        └── docker-compose.yml  ← PostgreSQL + tasks + NGINX
```

---

## Часть A. HTTPS/TLS

### Выбор варианта

Выбран **Вариант 1 — TLS на NGINX**, так как это ближе к индустриальной практике: приложение остаётся HTTP, а NGINX принимает HTTPS и проксирует трафик внутрь. Это позволяет управлять сертификатами централизованно, не трогая код приложения.

### Генерация самоподписанного сертификата

```bash
mkdir -p deploy/tls

openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout deploy/tls/key.pem \
  -out deploy/tls/cert.pem \
  -days 365 \
  -subj "/CN=localhost"
```

- `key.pem` — приватный ключ (добавлен в `.gitignore`, не коммитится)
- `cert.pem` — публичный сертификат (добавлен в `.gitignore`)

### Конфигурация NGINX (`deploy/tls/nginx.conf`)

```nginx
events {}

http {
  server {
    listen 8443 ssl;
    server_name localhost;

    ssl_certificate     /etc/nginx/tls/cert.pem;
    ssl_certificate_key /etc/nginx/tls/key.pem;

    location / {
      proxy_pass http://tasks:8082;
      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-Proto https;
      proxy_set_header X-Request-ID $http_x_request_id;
      proxy_set_header Authorization $http_authorization;
    }
  }
}
```

NGINX слушает порт 8443 по HTTPS и проксирует все запросы в сервис tasks на порт 8082.

### docker-compose (`deploy/tls/docker-compose.yml`)

```yaml
services:
  db:
    image: postgres:16-alpine
    container_name: postgres
    environment:
      - POSTGRES_USER=tasks
      - POSTGRES_PASSWORD=tasks
      - POSTGRES_DB=tasks
    ports:
      - "5432:5432"

  tasks:
    build:
      context: ../..
      dockerfile: services/tasks/Dockerfile
    container_name: tasks
    environment:
      - AUTH_GRPC_ADDR=host.docker.internal:50051
      - TASKS_PORT=8082
      - DB_DSN=postgres://tasks:tasks@db:5432/tasks?sslmode=disable
    depends_on:
      - db
    extra_hosts:
      - "host.docker.internal:host-gateway"

  nginx:
    image: nginx:latest
    container_name: nginx
    ports:
      - "8443:8443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./cert.pem:/etc/nginx/tls/cert.pem
      - ./key.pem:/etc/nginx/tls/key.pem
    depends_on:
      - tasks
```

---

## Часть B. База данных и защита от SQL-инъекций

### Таблица tasks (миграция)

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE TABLE IF NOT EXISTS tasks (
    id          TEXT PRIMARY KEY DEFAULT gen_random_uuid()::text,
    title       TEXT NOT NULL,
    description TEXT,
    done        BOOLEAN DEFAULT false,
    created_at  TIMESTAMP DEFAULT now()
);
```

Миграция выполняется автоматически при старте сервиса.

### Уязвимый запрос (демонстрация проблемы)

```go
// SearchUnsafe — УЯЗВИМЫЙ поиск (только для демонстрации!)
query := "SELECT id, title, description, done FROM tasks WHERE title = '" + title + "'"
rows, err := r.db.QueryContext(ctx, query)
```

Если передать `title = ' OR '1'='1`, запрос превращается в:
```sql
SELECT id, title, description, done FROM tasks WHERE title = '' OR '1'='1'
```
Это вернёт **все** записи из таблицы — фильтрация обходится.

### Безопасный запрос (параметризованный)

```go
// SearchSafe — безопасный поиск с параметризованным запросом
rows, err := r.db.QueryContext(ctx, `
    SELECT id, title, description, done FROM tasks WHERE title = $1
`, title)
```

Пользовательский ввод передаётся как параметр `$1` — БД воспринимает его как обычный текст, а не как часть SQL. Инъекция невозможна.

### Обработка ошибок БД

```go
if err != nil {
    // Подробности — только в лог (на сервере)
    h.Log.Error("failed to search tasks",
        zap.String("request_id", reqID),
        zap.Error(err),
    )
    // Клиенту — безопасное сообщение без деталей БД
    http.Error(w, "internal error", http.StatusInternalServerError)
    return
}
```

---

## Инструкция запуска

### 1. Запустите auth сервис

```bash
go run ./services/auth/cmd/auth
```

### 2. Запустите весь стенд (PostgreSQL + tasks + NGINX)

```bash
cd deploy/tls
docker compose up -d
```

### 3. Откройте интерфейсы

| Сервис | Адрес |
|---|---|
| HTTPS (через NGINX) | https://localhost:8443 |
| PostgreSQL | localhost:5432 |

---

## Проверка через Postman

### 1. Создание задачи (POST)

- Method: `POST`
- URL: `https://localhost:8443/tasks`
- Headers: `Authorization: Bearer my-test-token`, `Content-Type: application/json`
- Body: `{"title": "SQL safe task", "description": "use params"}`

![](https://github.com/krrristina/PR5_sem2/blob/main/screenshots/создание%20заадачт.png)

### 2. Получение всех задач (GET)

- Method: `GET`
- URL: `https://localhost:8443/tasks`
- Headers: `Authorization: Bearer my-test-token`

![](https://github.com/krrristina/PR5_sem2/blob/main/screenshots/получение%20задач.png)

### 3. Безопасный поиск

- Method: `GET`
- URL: `https://localhost:8443/tasks/search?title=SQL safe task`
- Headers: `Authorization: Bearer my-test-token`

![](https://github.com/krrristina/PR5_sem2/blob/main/screenshots/безопасный%20поиск.png)

### 4. Демонстрация защиты от SQL-инъекции

- Method: `GET`
- URL: `https://localhost:8443/tasks/search?title=' OR '1'='1`
- Headers: `Authorization: Bearer my-test-token`

Параметризованный запрос воспринимает ввод как обычный текст — возвращается пустой массив `[]`, инъекция не срабатывает.
![](https://github.com/krrristina/PR5_sem2/blob/main/screenshots/демонстрация%20уязвимости.png)

---

## Контрольные вопросы

### Вопрос 1. Какие свойства даёт TLS соединению?

TLS обеспечивает три свойства: **конфиденциальность** — данные шифруются и не могут быть прочитаны третьими лицами; **целостность** — данные не могут быть изменены в процессе передачи; **аутентификация** — клиент может убедиться что общается именно с нужным сервером, а не с посредником.

### Вопрос 2. Почему самоподписанный сертификат не подходит для реального продакшна?

Самоподписанный сертификат не выдан доверенным удостоверяющим центром (CA). Браузеры и клиенты не доверяют таким сертификатам и показывают предупреждение. В продакшне используют сертификаты от доверенных CA (например Let's Encrypt), которые браузеры принимают без предупреждений.

### Вопрос 3. В чём отличие TLS-терминации на NGINX от TLS в приложении?

При TLS-терминации на NGINX — шифрование обрабатывает NGINX, а приложение получает уже расшифрованный HTTP трафик. Это проще в управлении: смена сертификата не требует изменений в коде приложения. При TLS в приложении — само приложение занимается шифрованием, что даёт сквозное шифрование, но усложняет управление сертификатами.

### Вопрос 4. Как возникает SQL-инъекция?

SQL-инъекция возникает когда пользовательский ввод напрямую вставляется в строку SQL-запроса без экранирования. Злоумышленник может передать специально сформированную строку которая изменит логику запроса — например обойдёт фильтрацию, получит все данные или удалит таблицу.

### Вопрос 5. Почему параметризованный запрос защищает от SQLi?

При параметризованном запросе пользовательский ввод передаётся отдельно от SQL-шаблона. БД сначала компилирует шаблон запроса, а затем подставляет параметр как данные — он никогда не интерпретируется как SQL-код. Даже если пользователь передаст `' OR '1'='1`, это будет воспринято как обычная строка для поиска.

### Вопрос 6. Почему детали ошибок БД нельзя показывать клиенту?

Детали ошибок БД могут раскрыть внутреннюю структуру базы: названия таблиц, столбцов, тип СУБД. Эта информация помогает злоумышленнику подобрать атаку. Клиенту возвращается только безопасное сообщение (`internal error`), а подробности записываются в лог на сервере.
