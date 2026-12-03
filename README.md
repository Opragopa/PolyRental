<div align="center">

# PolyRental

**Оборудование медиацентра — от заявки до возврата.**

Telegram-бот · Mini App · Веб-интерфейс

[![CI](https://github.com/Opragopa/PolyRental/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/Opragopa/PolyRental/actions/workflows/ci-cd.yml)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

[Быстрый старт](#быстрый-старт) · [Документация](docs/README.md) · [История изменений](CHANGELOG.md) · [Планы](ROADMAP.md)

</div>

PolyRental помогает организовать бесплатную аренду оборудования медиацентра «Полимер». Пользователи выбирают технику и сроки, сотрудники согласуют заявки, готовят комплекты, фиксируют выдачу и проверяют возврат. Telegram Mini App и сайт используют общий интерфейс.

## Что умеет

| Для пользователя | Для команды |
| --- | --- |
| Каталог с фотографиями, корзина и календарь доступности | Проверка заявок, согласование изменений и назначение ответственных |
| Заявки, история и уведомления об этапах аренды | Подготовка, выдача, осмотр и приём оборудования |
| Защищённая анкета и скачивание расписки | Учёт экземпляров, комплектации, ремонта и внешней занятости |
| Поддержка, напоминания и календарная подписка | CSV-импорт, роли сотрудников и журнал действий |

Доступность повторно проверяется сервером при подтверждении заявки. Неподтверждённые заявки не резервируют оборудование. Даты и время отображаются по Москве.

## Быстрый старт

Нужны **Docker с Compose v2** и Telegram-бот, созданный через BotFather. Для входа пользователей через Telegram понадобится публичный HTTPS-адрес.

**1. Подготовьте окружение**

```sh
git clone https://github.com/Opragopa/PolyRental.git
cd PolyRental
cp .env.example .env
```

В PowerShell вместо `cp` можно использовать `Copy-Item .env.example .env`.

Заполните в `.env`:

- `BOT_TOKEN`, `BOT_USERNAME` — токен и имя бота без `@`.
- `ADMIN_IDS`, `PII_ADMIN_IDS` — сотрудники и отдельный список доступа к персональным данным.
- `SESSION_SECRET`, `ICAL_TOKEN`, `PII_MASTER_KEY`, `BACKUP_MASTER_KEY` — четыре независимых случайных значения.
- `OPERATOR_NAME`, `OPERATOR_ADDRESS`, `OPERATOR_CONTACT` — реквизиты оператора.
- `PUBLIC_URL` — базовый адрес; локально `http://localhost:8000`, снаружи ваш HTTPS-домен.

Для каждого секрета отдельно выполните `python3 -c "import secrets; print(secrets.token_urlsafe(32))"` (в Windows команда Python может называться `python`). Ключи шифрования сохраняйте отдельно от данных: они нужны для восстановления документов и резервных копий. Перед внешним запуском замените локальный пароль `POSTGRES_PASSWORD`.

Полный справочник: [настройки окружения](docs/configuration.md).

**2. Соберите и запустите приложение**

```sh
docker compose -f compose.yaml -f compose.miniapp.yaml build bot miniapp
docker compose -f compose.yaml -f compose.miniapp.yaml up -d db redis
docker compose -f compose.yaml -f compose.miniapp.yaml run --rm miniapp alembic upgrade head
docker compose -f compose.yaml -f compose.miniapp.yaml up -d bot miniapp
```

**3. Откройте интерфейс**

| Адрес | Назначение |
| --- | --- |
| `http://localhost:8000/miniapp?preview=1` | Демонстрация без отправки заявок |
| `/miniapp` | Telegram Mini App |
| `/site` | Сайт с входом через Telegram |
| `/health` | Проверка готовности и версия приложения |

Для полноценной работы настройте HTTPS, Main Mini App URL и домен входа в BotFather по [инструкции развёртывания](docs/deployment.md). Для получения уведомлений пользователь должен начать диалог с ботом.

## Как устроен проект

**Python / FastAPI / aiogram** обслуживают API, сайт и бота. **PostgreSQL** хранит данные, **Alembic** управляет схемой, **Redis** кэширует публичные данные. Без Redis приложение обращается к PostgreSQL напрямую.

```text
app/          Сервер, бот, общий интерфейс сайта и Mini App
alembic/      Миграции базы данных
nginx/        Примеры конфигурации обратного прокси
docs/         Настройка, сценарии работы, решения и протоколы проверок
scripts/      Развёртывание, резервные копии и инструменты проверки
tests/        Серверные и браузерные проверки
tools/        Окружение для браузерной и Telegram-приёмки
```

Персональные данные и документы шифруются на уровне приложения. Складские роли и доступ к полным персональным данным назначаются независимо. Подробнее: [роли](docs/design/roles.md), [работа с системой](docs/usage.md), [хранение и восстановление](docs/storage-and-retention.md).

## Разработка и проверки

```sh
docker compose --profile test run --rm --build test
```

Тесты используют отдельную БД `polyrental_test`. GitHub Actions проверяет сервер, миграции, резервное копирование, документы и интерфейс в Chromium и WebKit. Команды для локальных браузерных проверок — в [стратегии тестирования](docs/testing-strategy.md).

Версия исходного кода хранится в [VERSION](VERSION). Результаты CI относятся к конкретному коммиту; история ручных проверок находится в `docs/qa/`.

## Документация

- [Настройка окружения](docs/configuration.md) и [развёртывание](docs/deployment.md).
- [Сценарии работы](docs/usage.md), [права сотрудников](docs/design/roles.md) и [требования](requirements.md).
- [Резервные копии и сроки хранения](docs/storage-and-retention.md).
- [Изолированная среда приёмки](docs/qa/acceptance-environment.md) и [чек-лист](docs/qa/miniapp-acceptance.md).
- [Все разделы документации](docs/README.md), [CHANGELOG](CHANGELOG.md) и [ROADMAP](ROADMAP.md).
