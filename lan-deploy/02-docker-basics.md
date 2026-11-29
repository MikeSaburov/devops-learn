# 02. Docker: образ, контейнер, Dockerfile и Compose

Разбор на реальных файлах `workout-home`. Задача — понять, что происходит,
когда ты пишешь `docker compose build` и `docker compose up`.

## 1. Три уровня

```text
Dockerfile  --build-->  образ (image)  --run-->  контейнер (container)
docker-compose.yml  --up-->  сеть + volume + несколько контейнеров
```

### Образ

Образ — это замороженный шаблон: файловая система плюс инструкция запуска.
Внутри образа лежит всё, что нужно программе: базовый Linux, Node.js,
зависимости, собранный код. Образ не меняется, пока ты не соберёшь новый.

Аналогия: образ — это чертёж или установочный диск.

### Контейнер

Контейнер — запущенный экземпляр образа. У него есть процесс, имя, сеть,
своя временная файловая система. Если контейнер удалить, изменения внутри
него пропадут (кроме данных в volume).

Аналогия: контейнер — это процесс, запущенный по чертежу.

Один образ может запустить сколько угодно контейнеров.

### Слои

Каждая инструкция `FROM`, `COPY`, `RUN` создаёт слой. Docker кэширует слои:
если `package.json` не менялся, `npm ci` повторно не выполняется. Поэтому
в Dockerfile сначала копируют только файлы зависимостей, а исходники — позже.
Так сборка после правки кода не переустанавливает все пакеты.

## 2. Dockerfile

Файл: `Sport/workout-home/Dockerfile`.

### Плохой вариант

Если собрать всё в одном stage, получится так:

```dockerfile
FROM node:24-alpine
WORKDIR /app
COPY . .
RUN npm ci && npm run build
CMD ["npm", "start"]
```

Проблемы:

- в итоговый образ попадают исходники, тесты и dev-зависимости — он огромный;
- процесс работает от root;
- любая правка кода сбрасывает кэш `npm ci`, сборка каждый раз долгая;
- нет отдельного образа для миграций.

Наш Dockerfile решает это multi-stage сборкой: несколько stage, в финальный
образ попадает только последний.

### Stage `deps` — зависимости

```dockerfile
FROM node:24-alpine AS deps
WORKDIR /app
ENV NEXT_TELEMETRY_DISABLED=1
COPY package.json package-lock.json ./
RUN npm ci
```

- `FROM node:24-alpine AS deps` — берём маленький Alpine-образ с Node 24
  и называем stage `deps`.
- `WORKDIR /app` — все следующие команды выполняются в `/app`.
- `COPY package.json package-lock.json ./` — сначала только манифесты.
- `npm ci` — ставит зависимости строго по `package-lock.json`.

Зачем отдельно: слой `npm ci` кэшируется и не пересобирается, пока не
изменились `package.json` или `package-lock.json`.

### Stage `builder` — сборка Next.js

```dockerfile
FROM node:24-alpine AS builder
WORKDIR /app
ENV NEXT_TELEMETRY_DISABLED=1
# Фиктивный DATABASE_URL только для сборки: Next.js импортирует
# модули роутов, а src/db/index.ts проверяет наличие переменной.
ENV DATABASE_URL=postgres://build:build@127.0.0.1:5432/build
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build
```

Почему здесь фиктивный `DATABASE_URL`: при сборке Next.js импортирует модули
всех роутов, чтобы собрать конфигурацию. `src/db/index.ts` при импорте
проверяет переменную и падает, если её нет. Настоящий `.env` в образ
намеренно не копируется (секреты не должны попадать в слои), а базы `db`
на этапе сборки ещё не существует. Поэтому даём заглушку, которая нужна
только для проверки наличия переменной. В `runner` она не попадает:
это отдельный `FROM`, а реальное значение приходит из compose при запуске.

- `COPY --from=deps` — забираем `node_modules` из предыдущего stage.
- `COPY . .` — копируем исходники. `.dockerignore` выкидывает лишнее.
- `npm run build` — Next.js собирает production-версию в `.next/`.

Здесь есть dev-зависимости и исходники, но этот stage в финальный образ
не попадёт.

### Stage `runner` — то, что реально запускается

```dockerfile
FROM node:24-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
ENV PORT=3000
ENV HOSTNAME=0.0.0.0

RUN addgroup --system --gid 1001 nodejs \
  && adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs
EXPOSE 3000
CMD ["node", "server.js"]
```

- `NODE_ENV=production` — production-режим.
- `PORT=3000`, `HOSTNAME=0.0.0.0` — сервер слушает порт 3000 внутри
  контейнера. Наружу он не выходит: порт публикуется только на `127.0.0.1`.
- `addgroup` / `adduser` — создаём непривилегированного пользователя.
- `COPY --from=builder` — берём только результат сборки:
  - `public` — картинки, иконки, service worker;
  - `.next/standalone` — самодостаточный сервер Next.js;
  - `.next/static` — статические файлы.
- `USER nextjs` — процесс работает не от root.
- `EXPOSE 3000` — документация: «контейнер слушает 3000». Сам по себе
  порт наружу не открывает.
- `CMD ["node", "server.js"]` — команда запуска. `server.js` появляется
  в `.next/standalone` благодаря `output: "standalone"` в `next.config.ts`.

### Почему `.next/standalone` важен

Обычный `next start` требует весь `node_modules` и исходники. Режим
`standalone` заставляет Next.js собрать минимальный сервер и положить рядом
только те зависимости, которые реально используются. Поэтому финальный
образ получается небольшим.

### Stage `tools` — миграции и сид

```dockerfile
FROM deps AS tools
WORKDIR /app
COPY package.json package-lock.json drizzle.config.ts tsconfig.json ./
COPY drizzle ./drizzle
COPY src ./src
COPY scripts ./scripts
CMD ["npm", "run", "db:migrate"]
```

- Базируется на `deps`, поэтому внутри есть dev-зависимости (`drizzle-kit`,
  `tsx`).
- Копирует миграции, исходники и скрипты.
- По умолчанию запускает миграции. Compose переопределяет команду:
  `npm run db:migrate && npm run db:seed`.

Этот stage не нужен для работы приложения — только для одноразовых задач.

### `.dockerignore`

Файл `.dockerignore` говорит, что не отправлять в контекст сборки:
`node_modules`, `.next`, `.git`, `.data`, `.env`, логи. Это ускоряет сборку
и не даёт секретам попасть в образ.

## 3. Docker Compose

Файл `Sport/workout-home/docker-compose.yml` описывает не один контейнер,
а связку: база, приложение, миграции. Compose сам создаёт сеть, volume,
переменные окружения и порядок запуска.

### `name`

```yaml
name: workout-home
```

Имя проекта. От него зависят имена контейнеров, сети и volume:
`workout-home-db-1`, `workout-home_default`, `workout-home_workout_pgdata`.

### Сервис `db`

```yaml
db:
  image: postgres:17-alpine
  restart: unless-stopped
  environment:
    POSTGRES_DB: ${POSTGRES_DB:-workout}
    POSTGRES_USER: ${POSTGRES_USER:-workout}
    POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?Задай POSTGRES_PASSWORD в .env}
  volumes:
    - workout_pgdata:/var/lib/postgresql/data
  healthcheck:
    test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-workout} -d ${POSTGRES_DB:-workout}"]
    interval: 5s
    timeout: 5s
    retries: 12
```

- `image` — готовый образ из Docker Hub, собирать не нужно.
- `restart: unless-stopped` — перезапускать после падения или ребута,
  если контейнер не остановили вручную.
- `environment` — переменные для PostgreSQL. `${VAR:-default}` — значение
  из `.env` или значение по умолчанию; `${VAR:?текст}` — ошибка, если
  переменная не задана.
- `volumes` — данные базы лежат в named volume, а не внутри контейнера.
  Контейнер можно удалить — данные останутся.
- `healthcheck` — Docker каждые 5 секунд выполняет `pg_isready`. Пока база
  не готова, приложение не запустится.

### Сервис `app`

```yaml
app:
  build:
    context: .
    target: runner
  restart: unless-stopped
  environment:
    DATABASE_URL: postgres://${POSTGRES_USER:-workout}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB:-workout}
    APP_PASSWORD: ${APP_PASSWORD:?Задай APP_PASSWORD в .env}
    SESSION_SECRET: ${SESSION_SECRET:?Задай SESSION_SECRET в .env}
    AUTH_COOKIE_SECURE: "false"
    NODE_ENV: production
  ports:
    - "127.0.0.1:${APP_PORT:-3045}:3000"
  depends_on:
    db:
      condition: service_healthy
```

- `build.context: .` — собирать из текущей папки.
- `target: runner` — взять из Dockerfile stage `runner`.
- `DATABASE_URL` — строка подключения. Хост `db` — это имя сервиса,
  Docker разрешает его во внутренний IP. `127.0.0.1` здесь был бы
  неправильным: внутри контейнера это он сам.
- `ports: "127.0.0.1:3045:3000"` — слушать на loopback мини-ПК, порт 3045,
  и передавать в контейнер на порт 3000.
- `depends_on ... service_healthy` — запускать app только после того, как
  healthcheck базы станет зелёным.

### Сервис `migrate`

```yaml
migrate:
  build:
    context: .
    target: tools
  profiles: ["tools"]
  environment:
    DATABASE_URL: ...
    MIGRATION_DATABASE_URL: ...
  command: ["sh", "-c", "npm run db:migrate && npm run db:seed"]
  depends_on:
    db:
      condition: service_healthy
```

- `target: tools` — образ с dev-зависимостями и скриптами.
- `profiles: ["tools"]` — при обычном `docker compose up` этот сервис
  не запускается. Он предназначен для `docker compose run --rm migrate`.
- `command` — переопределяет `CMD` из Dockerfile: сначала миграции, потом сид.
- `depends_on` — база должна быть готова.

### Сеть

Compose создаёт внутреннюю сеть проекта. В ней сервисы видят друг друга
по именам: `db`, `app`, `migrate`. Наружу из этой сети ничего не выходит,
кроме опубликованного порта `app` на `127.0.0.1`.

### Volume

```yaml
volumes:
  workout_pgdata:
```

Именованный volume для данных PostgreSQL. Живёт отдельно от контейнеров.

## 4. Что делают команды

| Команда | Что происходит |
|---|---|
| `docker compose build` | собирает образы для сервисов с `build` |
| `docker compose up -d` | создаёт сеть и volume, запускает `db`, ждёт healthcheck, запускает `app` |
| `docker compose run --rm migrate` | запускает одноразовый контейнер `migrate`, применяет миграции и сид, удаляет контейнер |
| `docker compose ps` | показывает статус контейнеров проекта |
| `docker compose logs -f app` | смотрит логи приложения |
| `docker compose exec app sh` | заходит внутрь работающего контейнера |
| `docker compose down` | останавливает и удаляет контейнеры и сеть, volume сохраняется |
| `docker compose down -v` | **удаляет и volume с данными** — только осознанно |

## 5. Проверь себя

1. Чем образ отличается от контейнера?
2. Зачем `npm ci` вынесен в отдельный stage `deps`?
3. Почему в `runner` копируют только `standalone`, `static` и `public`,
   а не весь проект?
4. Почему `DATABASE_URL` указывает на `db`, а не на `127.0.0.1`?
5. Что произойдёт с данными, если выполнить `docker compose down -v`?
6. Почему порт опубликован как `127.0.0.1:3045:3000`, а не `3045:3000`?

## 6. Частые ошибки

| Ошибка | Что происходит |
|---|---|
| `localhost` в `DATABASE_URL` внутри контейнера | приложение ищет базу внутри себя, а не в соседнем контейнере |
| `docker compose up` без `.env` | Compose падает на `${VAR:?}` |
| изменил код, но не пересобрал образ | запускается старая версия |
| `3045:3000` вместо `127.0.0.1:3045:3000` | порт виден всей локальной сети |
| `docker compose down -v` | удалён volume, данные базы потеряны |
| `docker compose up` без `--build` после правок Dockerfile | используется старый образ |
| `Failed to collect page data ... Не задан DATABASE_URL` при сборке | Next.js импортирует модули роутов; в `builder` нужен фиктивный `DATABASE_URL` (см. раздел 2) |
