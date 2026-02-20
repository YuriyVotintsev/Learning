# День 36: Cargo продвинутый, conditional compilation, документация

- Профили сборки: `[profile.dev]` / `[profile.release]` — оптимизации, debug info, overflow checks
- Conditional compilation: `#[cfg(...)]`, `cfg!()`, `#[cfg_attr(...)]`, feature flags
- `#[cfg(target_os = "...")]` — кроссплатформенная компиляция
- `build.rs` — build scripts (≈ MSBuild pre-build events)
- Edition 2024 особенности (обзорно): `use<>` для precise capturing, строже `unsafe` блоки
- `examples/` директория — исполняемые примеры в крейте (`cargo run --example name`)
- Документация: `///` и `//!`, `cargo doc --open`, примеры кода в документации (выполняются как тесты)

---

## Практика (после Дней 34-36)

Рефакторинг CSV/INI парсера из Фазы 3 в библиотечный крейт с публичным API, разделением на модули. Добавить feature flags. Написать пример в `examples/`.
