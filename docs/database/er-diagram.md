[← Назад к разделу архитектуры](./README.md)

# ER-диаграмма БД (`PostgreSQL OLTP`)

| Параметр | Значение |
| :--- | :--- |
| **Статус** | `Draft` |
| **Автор** | `@sviatoslav-gusev` |
| **Обновлено** | 2026-12-25 |
| **Хранилище** | `PostgreSQL` (операционная БД — `OLTP`) |
| **Связанные документы** | [Интеграция с турникетами (СКУД)](./turnstile.md) |
| **Доска проекта** | [GitHub Projects — SystemGym](https://github.com/users/sviatoslav-gusev/projects/5) |

## 1. Границы схемы (`Scope / Out of Scope`)

* **Входит (`Scope`):** MVP-ядро для трёх сервисов — `booking-service`, `access-service` и `billing-service` (клиенты, клубы, абонементы, оплаты, занятия, брони, журнал проходов СКУД).
* **Не входит (`Out of Scope`):** аналитические витрины `DWH (OLAP)` (описываются отдельно в `mappings/`), расписание и зарплаты тренеров, ролевая модель админки (`RBAC`), лог уведомлений.

## 2. Схема таблиц и связей

```mermaid
erDiagram
    clubs ||--o{ memberships : "действует в"
    clubs ||--o{ sessions : "проводит"
    clubs ||--o{ access_logs : "фиксирует вход"
    clients ||--o{ memberships : "владеет"
    clients ||--o{ bookings : "записывается"
    clients ||--o{ access_logs : "проходит"
    memberships ||--o{ payments : "оплачивается"
    sessions ||--o{ bookings : "содержит места"

    clubs {
        bigint club_id PK
        varchar name
        varchar timezone
        boolean is_active
    }

    clients {
        bigint client_id PK
        varchar display_name
        boolean is_active
        timestamptz created_at
    }

    memberships {
        bigint membership_id PK
        bigint client_id FK
        bigint club_id FK
        varchar status "active, paused, expired"
        date starts_at
        date ends_at
        integer freeze_days_left
    }

    payments {
        bigint payment_id PK
        bigint membership_id FK
        numeric amount
        varchar status "pending, paid, failed, refunded"
        varchar external_tx_id UK
        timestamptz paid_at
    }

    sessions {
        bigint session_id PK
        bigint club_id FK
        varchar title
        timestamptz starts_at
        integer capacity
    }

    bookings {
        bigint booking_id PK
        bigint client_id FK
        bigint session_id FK
        varchar status "confirmed, cancelled, attended"
        timestamptz created_at
        timestamptz cancelled_at
    }

    access_logs {
        uuid event_id PK
        bigint club_id FK
        bigint client_id FK
        varchar turnstile_id
        varchar direction "in, out"
        varchar credential_type "qr, nfc"
        boolean allow
        varchar deny_reason
        timestamptz event_time
    }
```

## 3. Ключевые решения и ограничения

| Таблица | Решение | Зачем |
| :--- | :--- | :--- |
| `clients` | Флаг `is_active` вместо физического `DELETE` (*soft delete*) | Сохраняет историю броней, оплат и проходов через турникет |
| `bookings` | Статус `cancelled` + поле `cancelled_at` | Позволяет отменить бронь без потери аналитики отмен и повторных записей |
| `memberships` | Статус `paused` + `freeze_days_left` | Поддержка сценария заморозки абонемента |
| `payments` | Уникальный индекс по `external_tx_id` | Защита от дублей при повторном webhook от платёжного шлюза |
| `access_logs` | Уникальный ключ `(turnstile_id, event_time, client_id)` | Идемпотентная досылка накопленных событий из офлайн-буфера СКУД |

## 4. Открытые вопросы (`Open Questions`)

| № | Вопрос | Кто отвечает | Статус |
| :-: | :--- | :--- | :--- |
| 1 | Нужен ли единый сетевой абонемент (многие-ко-многим `memberships ↔ clubs`) вместо одного `club_id`? | Product Owner | Открыт |
| 2 | Срок хранения записей в `access_logs` и нужна ли архивация / партиционирование по месяцам? | Backend / DBA | В обсуждении |
