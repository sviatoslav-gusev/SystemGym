# TurboGym — платформа фитнес-клуба

Учебный демо-репозиторий системного аналитика к лекции №15. Здесь собраны единая база знаний проекта (`docs/`), схемы архитектуры и связка с трекером задач в **GitHub Projects**.

## Быстрая навигация

* **База знаний:** [docs/README.md](./docs/README.md)
* **Архитектура системы:** [docs/architecture/README.md](./docs/architecture/README.md)
* **Пример спецификации:** [Интеграция с турникетами (СКУД)](./docs/architecture/turnstile.md)
* **Трекер задач (доска):** [GitHub Projects — TurboGym](https://github.com/users/sviatoslav-gusev/projects/<N>)
* **Список всех задач:** [Issues](https://github.com/sviatoslav-gusev/<репо>/issues)

## Структура репозитория

```text
.
├── README.md
└── docs/
    ├── README.md
    ├── architecture/
    │   ├── README.md
    │   └── turnstile.md
    ├── api/           (планируется)
    ├── features/      (планируется)
    ├── mappings/      (планируется)
    ├── solutions/     (планируется)
    └── meetings/      (планируется)
```

## Как мы работаем с задачами (DoR и DoD)

* **Definition of Ready (можно брать в работу):**
  * описан бизнес-смысл и ожидаемый результат;
  * есть ссылки на макеты, контракт API и изменения в БД;
  * нет открытых блокеров.
* **Definition of Done (задача готова):**
  * код прошёл ревью и покрыт тестами;
  * документация в `docs/` обновлена;
  * фича выкачена на стенд / в прод.

## Текущий фокус

* [#1 Compose User Stories](https://github.com/sviatoslav-gusev/<репо>/issues/1) — сбор базовых пользовательских историй для MVP.
* [#3 Meeting with client TurboGym](https://github.com/sviatoslav-gusev/<репо>/issues/3) — установочная встреча по записи, отмене и СКУД.
