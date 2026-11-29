# 01. Docker на Ubuntu 26.04

## Цель

Поставить на мини-ПК Docker и Docker Compose, чтобы приложения и базы данных
запускались в контейнерах, а не собирались вручную на хосте.

## Почему `docker.io`, а не `docker-ce`

У Docker есть два пути установки:

1. **Официальный репозиторий Docker CE** (`download.docker.com`). Обычно это
   рекомендуемый вариант, но репозиторий привязан к кодовому имени Ubuntu.
   Для свежей 26.04 (`resolute`) пакетов там может ещё не быть.
2. **Репозиторий Ubuntu** — пакет `docker.io`. В 26.04 это Docker 29.1.3,
   свежая версия, которая уже проверена под эту систему.

Для домашнего мини-ПК выбран второй путь: меньше движущихся частей и никаких
сюрпризов с отсутствующим кодовым именем. Если позже понадобится именно CE,
переход возможен, но для наших задач разницы нет.

## Команды

На ноутбуке:

```bash
ssh minipc
```

На мини-ПК:

```bash
# 1. Обновить список пакетов
sudo apt update

# 2. Поставить Docker и плагин compose
sudo apt install -y docker.io docker-compose-v2

# 3. Включить автозапуск демона и запустить его сейчас
sudo systemctl enable --now docker

# 4. Разрешить пользователю работать с Docker без sudo
sudo usermod -aG docker "$USER"
```

После этого — выйти и зайти заново, иначе новая группа не применится:

```bash
exit
ssh minipc
```

Проверка:

```bash
docker --version
docker compose version
docker run --rm hello-world
```

Ожидаемый результат:

```text
Docker version 29.1.3, build 29.1.3-0ubuntu4.1
Docker Compose version 2.40.3+ds1-0ubuntu1
...
Hello from Docker!
```

## Разбор команд

| Команда | Что делает |
|---|---|
| `apt update` | обновляет список доступных пакетов из репозиториев |
| `apt install docker.io` | ставит Docker Engine, containerd и CLI |
| `apt install docker-compose-v2` | ставит плагин, который даёт команду `docker compose` |
| `systemctl enable --now docker` | `enable` — автозапуск при загрузке, `--now` — старт сразу |
| `usermod -aG docker "$USER"` | добавляет пользователя в группу `docker`; `-a` — дописать, а не заменить все группы |
| `docker run --rm hello-world` | скачивает тестовый образ, запускает контейнер и удаляет его (`--rm`) |

## Что под капотом

- **Docker daemon** (`dockerd`) — служба, которая управляет контейнерами.
  CLI `docker` только отправляет ей команды через сокет.
- **containerd** — низкоуровневый движок, который непосредственно запускает
  контейнеры.
- **Образ** — неизменяемый шаблон. **Контейнер** — запущенный экземпляр образа.
- `docker run` сначала ищет образ локально, потом тянет слои из registry
  (Docker Hub), затем создаёт контейнер и запускает процесс.

## Если что-то пошло не так

| Симптом | Причина и решение |
|---|---|
| `permission denied while trying to connect to the Docker daemon` | группа `docker` не применилась. Проверь `groups`, выйди из SSH и зайди снова. Временно можно `newgrp docker` |
| `docker: command not found` | пакет не установился. Проверь `apt install docker.io` |
| `docker: 'compose' is not a docker command` | не установлен `docker-compose-v2` |
| `Cannot connect to the Docker daemon` | демон не запущен: `sudo systemctl status docker`, затем `sudo systemctl start docker` |
| `hello-world` не скачивается | нет доступа к Docker Hub или DNS. Проверь `curl -I https://registry-1.docker.io/v2/` |
| `Is the docker daemon running?` после установки | проверь `sudo systemctl status docker` и логи: `journalctl -u docker -n 50` |

## Важно: UFW и Docker

Docker сам управляет правилами iptables. Если опубликовать порт как
`0.0.0.0:3045:3000`, контейнер может оказаться доступен из сети **в обход
UFW**. Поэтому во всех compose-файлах мы будем писать только так:

```yaml
ports:
  - "127.0.0.1:3045:3000"
```

Это значит: «слушать только на loopback-интерфейсе мини-ПК». Из ЛС такой порт
недоступен, туда пускает только nginx.

## Итог

- Установлен Docker 29.1.3 и Compose 2.40.3.
- Пользователь добавлен в группу `docker`, проверка `hello-world` прошла.
- Порты 80/443 на мини-ПК уже открыты, nginx работает.
- Docker Hub доступен, значит сборка образов и скачивание `postgres` проблем
  не вызовут.

## Дальше

Этап 2 — `workout-home`: копируем проект на мини-ПК, создаём `.env`,
собираем образ, применяем миграции и запускаем приложение.
