# День 55: Declarative macros (macro_rules!)

- Declarative macros (`macro_rules!`) — pattern matching на синтаксисе
- Фрагменты: `$x:expr`, `$x:ty`, `$x:ident`, `$x:tt` и др. — типы pattern-ов в макросах
- Повторения: `$($x:expr),*` — обработка переменного числа аргументов
- `compile_error!` — ошибка на этапе компиляции
- Когда `macro_rules!` достаточно
