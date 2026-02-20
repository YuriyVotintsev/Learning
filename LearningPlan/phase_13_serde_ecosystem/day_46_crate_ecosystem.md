# День 46: Экосистема крейтов

- `regex` — регулярные выражения
- `chrono` / `time` — дата и время (≈ `DateTime`, `TimeSpan`)
- `rand` — генерация случайных чисел (≈ `System.Random`)
- `itertools` — расширенные итераторы: `.tuple_windows()`, `.group_by()`, `.sorted()`, `.unique()`
- `strum` — derive-макросы для enum: `Display`, `EnumString`, `EnumIter`
- `derive_more` — derive-макросы для стандартных trait'ов (`Display`, `From`, `Into`, `Add`)
- `reqwest` (sync) — HTTP-клиент без async (≈ `HttpClient`); async-версия будет в Фазе 15
- `uuid` — генерация и парсинг UUID (≈ `System.Guid`)
- `dotenvy` — переменные окружения из `.env` файла
- `std::env` — работа с переменными окружения
- `bytes` — эффективная работа с байтовыми буферами

---

## Практика (после Дней 45-46)

CLI-утилита с `clap` для чтения конфигурации из TOML, обработки данных и вывода в JSON. Логирование через `tracing`.
