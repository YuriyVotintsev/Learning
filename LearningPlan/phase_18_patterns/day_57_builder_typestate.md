# День 57: Паттерны: builder, typestate, RAII, API design

- Builder pattern (особенно для конфигураций, с `Option<T>` полями)
- Typestate pattern (состояние в системе типов — compile-time state machine)
- Extension trait pattern (добавление методов к чужим типам через trait)
- RAII (≈ `IDisposable`, но через `Drop` — автоматически)
- Prefer `&str` over `String` в аргументах, `impl Into<String>` для гибкости
- API дизайн: `AsRef<str>`, `Into<String>`, `impl AsRef<Path>` — гибкие аргументы функций
