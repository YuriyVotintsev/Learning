# День 13: Copy/Clone, Drop

- `Copy` vs `Clone` (≈ value type vs deep copy)
- Какие типы `Copy`: все примитивы (`i32`, `f64`, `bool`, `char`), кортежи из `Copy`-типов, `&T`. Какие не `Copy`: `String`, `Vec<T>`, любой тип с heap-аллокацией
- Стратегия: `.clone()` / `.to_owned()` как осознанный приём — не стесняться клонировать на этапе обучения
- `Drop` trait — вызывается при выходе из scope (≈ `IDisposable.Dispose()`, но автоматически)
