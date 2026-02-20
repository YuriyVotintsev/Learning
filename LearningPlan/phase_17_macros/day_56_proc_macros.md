# День 56: Procedural macros

- Procedural macros: derive, attribute, function-like
- `syn` + `quote` — парсинг и генерация AST
- Когда макросы оправданы, а когда generic'и лучше
- Отладка макросов: `cargo-expand` для раскрытия, `eprintln!` в proc macros, `trace_macros!` (nightly)

---

## Практика (после Дней 55-56)

Derive-макрос для автогенерации `Builder` паттерна.
