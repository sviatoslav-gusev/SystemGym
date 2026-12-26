[← На главную репозитория](../README.md)

# База знаний проекта

Единый источник правды (Single Source of Truth) по устройству платформы **SystemGym**: архитектура, контракты API, требования к фичам, маппинги данных и договорённости с бизнесом.

## Разделы документации

| Папка | Что хранится внутри | Статус |
| :--- | :--- | :---: |
| [architecture/](./architecture/README.md) | Общая схема системы, интеграции (включая [СКУД](./architecture/turnstile.md)) | `Active` |
| `api/` | Спецификации OpenAPI / Swagger и примеры запросов | `Planned` |
| `features/` | Требования и ТЗ на отдельные фичи (например, отмена бронирования) | `Planned` |
| [database/](./database/README.md) | Описание БД системы, ER-диаграммы | `Active` |
| `mappings/` | S2T-маппинги и описание витрин данных | `Planned` |
| `solutions/` | Короткие записи архитектурных решений | `Planned` |
| [meetings/](./meetings/README.md) | Протоколы встреч и зафиксированные договорённости | `Active` |

## Связка с трекером

* Задачи и прогресс: [Доска GitHub Projects](https://github.com/users/sviatoslav-gusev/projects/5)
* Все тикеты репозитория: [Issues](https://github.com/sviatoslav-gusev/SystemGym/issues)

## Правила ведения файлов

1. Имена файлов и папок пишем латиницей в `kebab-case` (например, `cancel-booking.md`).
2. В шапке каждого документа заполняем **паспорт**: статус (`Draft` / `In Review` / `Approved`), автор, дата и ссылки на задачи.
3. Между файлами внутри этого репозитория используем **относительные** ссылки (`./turnstile.md`, `../README.md`), а на `Project` и `Issues` — **абсолютные** URL.
