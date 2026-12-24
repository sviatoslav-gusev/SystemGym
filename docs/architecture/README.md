[← К оглавлению базы знаний](../README.md)

# Архитектура системы

| Параметр | Значение |
| :--- | :--- |
| **Статус** | `Approved` |
| **Владелец раздела** | Системный аналитик (`@sviatoslav-gusev`) |
| **Обновлено** | 2026-12-24 |
| **Доска проекта** | [GitHub Projects — TurboGym](https://github.com/users/sviatoslav-gusev/projects/<N>) |

В этом разделе собрана верхнеуровневая архитектура платформы фитнес-клуба: основные сервисы, интеграции с внешними системами и оборудованием, а также хранилища данных.

## 1. Общая схема системы

```mermaid
flowchart LR
    subgraph Clients["Клиентские приложения"]
        M["Мобильное приложение<br/>(iOS / Android)"]
        W["Админ-панель<br/>(Web)"]
    end

    subgraph External["Оборудование и внешние сервисы"]
        T["Турникеты (СКУД)"]
        P["Платёжный шлюз"]
        N["Push / SMS-провайдер"]
    end

    subgraph Backend["Backend API"]
        BS["booking-service<br/>(расписание, брони)"]
        AS["access-service<br/>(проход и QR/NFC)"]
        PS["billing-service<br/>(абонементы, оплаты)"]
    end

    subgraph Data["Хранение данных"]
        OLTP[("PostgreSQL (OLTP)")]
        OLAP[("DWH (OLAP)")]
    end

    M --> BS
    W --> BS
    T --> AS
    BS --> OLTP
    AS --> OLTP
    PS --> OLTP
    BS --> PS
    PS --> P
    BS --> N
    OLTP -. "ETL / ELT" .-> OLAP
```

## 2. Документы в этом разделе

| Документ | Описание | Статус |
| :--- | :--- | :---: |
| [Интеграция с турникетами (СКУД)](./turnstile.md) | Проход по QR/NFC, контракт `POST /api/v1/access/check`, офлайн-режим | `Draft` |
| `er-diagram.md` | Схема реляционной БД PostgreSQL, ключи и ограничения | `Planned` |
| `integrations.md` | Интеграции с платёжным шлюзом и провайдером уведомлений | `Planned` |

## 3. Как добавлять новые документы

1. Создавайте файл через `Add file` → `Create new file` с путём `docs/architecture/<name>.md`.
2. Используйте базовый каркас: паспорт, контекст и цель, `Scope / Out of Scope`, схема/контракт, краевые случаи, НФТ, открытые вопросы.
3. Диаграммы по возможности оформляйте в блоках `mermaid` — они автоматически отрисовываются на GitHub и версионируются вместе с текстом.
