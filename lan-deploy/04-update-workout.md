# 04. Обновление workout-home без потери данных

Дата: 30.11.2026. Обновили приложение до коммита `bf57510` (v3).

## Что изменилось в приложении

- Редактирование тренировок задним числом.
- Теннис задним числом.
- Новых миграций нет, удалённых файлов нет.

## Главная мысль

Код и данные живут отдельно:

```text
образ приложения (код)          volume PostgreSQL (данные)
  можно заменить                    нельзя удалять
```

- `docker compose build` собирает новый образ.
- `docker compose up -d --no-deps --force-recreate app` заменяет только
  контейнер приложения.
- Контейнер `db` и volume `workout-home_workout_pgdata` не трогаются.
- `docker compose down -v` удалил бы volume. Мы его не запускали.

## Что сделали по шагам

| Шаг | Команда | Что произошло |
|---|---|---|
| 1 | `pg_dump` | сделали резервную копию базы |
| 2 | `docker tag ... before-v3` | сохранили старый образ для отката |
| 3 | `rsync` | скопировали код v3, не тронув `.env` |
| 4 | `docker compose build app migrate` | собрали новые образы |
| 5 | `npm run db:migrate` | применили только миграции, без сида |
| 6 | `up -d --no-deps --force-recreate app` | пересоздали только приложение |
| 7 | `ps`, `curl`, счётчики | проверили, что всё работает и данные на месте |

Команды целиком:

```bash
cd ~/apps/workout-home

# 1. Бэкап
mkdir -p ~/backups
BACKUP=~/backups/workout-$(date +%F-%H%M).dump
docker compose exec -T db pg_dump -U workout -d workout -Fc > "$BACKUP"
ls -lh "$BACKUP"

# 2. Старый образ
docker tag workout-home-app:latest workout-home-app:before-v3

# 3. Код (на ноутбуке)
rsync -a --exclude node_modules --exclude .next --exclude .data \
  --exclude .git --exclude .env --exclude .env.local \
  --exclude '*.log' /home/mike/dsh/Sport/workout-home/ \
  minipc:~/apps/workout-home/

# 4. Сборка
docker compose --profile tools build app migrate

# 5. Только миграции
docker compose run --rm --no-deps migrate sh -c "npm run db:migrate"

# 6. Новый контейнер приложения
docker compose up -d --no-deps --force-recreate app

# 7. Проверка
docker compose ps
curl -I https://workout.lan/login
```

## Почему база не затёрлась

1. Данные PostgreSQL лежат не в контейнере, а в named volume
   `workout-home_workout_pgdata`. Пересоздание контейнера `app` его не касается.
2. Мы не запускали `docker compose down -v` — именно эта команда удаляет volume.
3. Мы не запускали `db:seed`. Сид нужен для начального наполнения, а не для
   обновления.
4. Запускали только `db:migrate`: миграции меняют схему, а не удаляют данные.

## Результат

- Приложение v3 работает, `https://workout.lan/login` отвечает `200`.
- `db` — `healthy`, контейнер базы не перезапускался.
- Данные: `workout_sets=36`, `body_measurements=4`, `app_settings=1` —
  как до обновления. `workouts=5`: одна новая запись появилась при проверке
  новой функции.
- Бэкап: `~/backups/workout-2026-11-30-2245.dump` (37 КБ).
- Старый образ: `workout-home-app:before-v3`.

## Чего не делать при обновлении

| Нельзя | Почему |
|---|---|
| `docker compose down -v` | удалит volume вместе с данными |
| `docker compose run --rm migrate` | эта команда запускает ещё и `db:seed` |
| `rsync` без `--exclude .env` | перезапишет PIN и секреты на мини-ПК |
| `up -d` без `--force-recreate` после правки `.env` | контейнер останется со старыми переменными |

## Откат приложения

Если новый образ не поднимается:

```bash
docker tag workout-home-app:before-v3 workout-home-app:latest
docker compose up -d --no-deps --force-recreate app
docker compose logs --tail=50 app
```

Восстановление базы из дампа — отдельная аварийная операция. Перед ней нужно
остановиться и разобрать ситуацию: `pg_restore` с очисткой может удалить
таблицы, поэтому выполнять его «на всякий случай» нельзя.

## Короткая шпаргалка на следующий раз

```text
1. Бэкап базы.
2. Тег старого образа.
3. rsync кода без .env.
4. build app + migrate.
5. migrate только, без seed.
6. up --no-deps --force-recreate app.
7. Проверить HTTPS, ps, логи и счётчики.
```
