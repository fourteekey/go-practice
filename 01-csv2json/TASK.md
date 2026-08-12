# 01 — csv2json: CSV → JSON конвертер (CLI)

**Этап 1 · Фундамент · ~1 день**

## ТЗ

Утилита читает CSV и выводит JSON-массив объектов. Первая строка CSV — заголовки (они же ключи JSON).

Флаги:
- `-in` — путь к входному файлу; не задан → читать stdin
- `-out` — путь к выходному файлу; не задан → stdout
- `-pretty` — форматированный JSON с отступами

Пример:
```bash
cat data.csv | ./csv2json -pretty
./csv2json -in data.csv -out data.json
```

## Критерии приёмки

- [ ] Работает через пайп: `cat data.csv | ./csv2json -pretty`
- [ ] Используются `encoding/csv` и `encoding/json`
- [ ] Ядро — функция с сигнатурой вида `Convert(r io.Reader, w io.Writer, pretty bool) error`; `main` только парсит флаги и открывает файлы
- [ ] Некорректный CSV (разное число колонок) → понятная ошибка в stderr, exit code 1
- [ ] Пустой вход → валидный `[]`, не паника
- [ ] Table-driven тест на `Convert` минимум с 4 кейсами: норма, пустой вход, кривые колонки, кавычки/запятые в значениях

## Самопроверка

- Чем `io.Reader` в сигнатуре лучше, чем `os.ReadFile` внутри функции?
- Что вернёт `json.Marshal` для nil-слайса и для пустого слайса — и в чём разница?
- Почему `main` должен быть «тонким»?

## Структура

```
01-csv2json/
├── go.mod
├── main.go          // флаги, открытие файлов, вызов Convert
├── convert.go       // Convert(r io.Reader, w io.Writer, pretty bool) error
└── convert_test.go
```
