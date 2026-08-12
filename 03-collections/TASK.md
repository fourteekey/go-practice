# 03 — collections: Stack и Set на дженериках

**Этап 1 · Фундамент · ~1 день**

## ТЗ

Пакет-библиотека `collections` (без `main`):

- `Stack[T any]`: `Push`, `Pop`, `Peek`, `Len`. `Pop`/`Peek` на пустом стеке → `(zero, false)`
- `Set[T comparable]`: `Add`, `Remove`, `Contains`, `Union`, `Intersect`

## Критерии приёмки

- [ ] Покрытие тестами ≥ 80% (`go test -cover`)
- [ ] `Set` реализован через `map[T]struct{}`
- [ ] В `Stack` после `Pop` ссылка на снятый элемент зануляется (нет утечки для указателей)
- [ ] Godoc-комментарий на каждый экспортируемый тип и метод; `go doc` даёт читаемый вывод
- [ ] Есть `example_test.go` с функцией `ExampleStack` (проверяемый пример в godoc)

## Самопроверка

- Разница ограничений `any` и `comparable`. Почему `Set` не может быть `[T any]`?
- Почему `map[T]struct{}`, а не `map[T]bool`?
- Как получить zero value дженерик-типа внутри функции?

## Структура

```
03-collections/
├── go.mod
├── stack.go
├── stack_test.go
├── set.go
├── set_test.go
└── example_test.go
```
