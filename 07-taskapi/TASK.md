# 07 — taskapi: REST API-сервис (проект для резюме)

**Этап 3 · Проект · 2–3 уикенда · две итерации**

Этот проект стоит вынести в **отдельный репозиторий** (`github.com/<yourname>/taskapi`) —
он пойдёт в резюме. Здесь остаётся только ТЗ.

---

## Итерация 1 — база

### ТЗ

HTTP-сервис на стандартном `net/http` (роутинг `ServeMux` Go 1.22+: `GET /tasks/{id}`).

- Сущность `Task`: `id`, `title`, `status`, `created_at`
- CRUD: `POST /tasks`, `GET /tasks`, `GET /tasks/{id}`, `PATCH /tasks/{id}`, `DELETE /tasks/{id}`
- Хранилище: SQLite или PostgreSQL за интерфейсом `TaskRepository`
- Конфигурация через переменные окружения
- JSON-ответы, статусы 200/201/400/404/500, ошибки в формате `{"error": "..."}`

### Критерии приёмки

- [ ] Слои `handler → service → repository`; зависимости — интерфейсы, внедряются в конструкторах
- [ ] Интерфейс `TaskRepository` объявлен на стороне потребителя (в `service`), не рядом с реализацией
- [ ] Graceful shutdown: SIGTERM → сервер дорабатывает активные запросы (до 10 сек), закрывает БД
- [ ] Валидация: пустой `title` → 400
- [ ] Юнит-тесты хендлеров через `httptest` + мок-репозиторий, table-driven
- [ ] Middleware логирования запросов (`log/slog`): метод, путь, статус, длительность
- [ ] Multi-stage `Dockerfile`; `docker build` и запуск работают
- [ ] README: запуск, curl-примеры, схема архитектуры

---

## Итерация 2 — доработка

### ТЗ

- Пагинация списка: `?limit=&offset=`
- Фильтр по статусу: `?status=done`
- Идемпотентное обновление
- Rate limiter (N запросов/сек на IP) как middleware → 429 при превышении

### Критерии приёмки

- [ ] Rate limiter: `golang.org/x/time/rate` или свой token bucket
- [ ] Кривые `limit/offset` (буквы, отрицательные) → 400, не паника
- [ ] Интеграционный тест: реальная БД (docker или SQLite `:memory:`), сценарий create → list → update → delete
- [ ] Покрытие пакета `service` ≥ 70%
- [ ] Осмысленная git-история: атомарные коммиты

## Самопроверка

- Почему в Go интерфейсы «маленькие» и живут у потребителя?
- `http.Handler` vs `http.HandlerFunc` — в чём разница и как одно превращается в другое?
- Что даёт `r.Context()` в хендлере и когда он отменяется?

## Структура (целевая)

```
taskapi/
├── go.mod
├── cmd/taskapi/main.go       // сборка зависимостей, запуск
├── internal/
│   ├── handler/              // HTTP-слой
│   ├── service/              // бизнес-логика + интерфейс TaskRepository
│   └── storage/              // реализация репозитория
├── Dockerfile
└── README.md
```
