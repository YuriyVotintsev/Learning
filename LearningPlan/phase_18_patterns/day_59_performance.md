# День 59: Производительность и инструменты

- Профилирование: `cargo flamegraph`, `perf` (Linux) / `Instruments` (macOS) / `ETW` (Windows)
- `cargo-expand` — развёртывание макросов для понимания кодогенерации
- `cargo-deny` / `cargo-audit` — аудит безопасности зависимостей, проверка лицензий
- `cargo-outdated` — проверка обновлений зависимостей
- Оптимизация аллокаций: `.with_capacity()`, `SmallVec`, переиспользование буферов
- LTO (Link-Time Optimization): `[profile.release] lto = true`
- `cargo-bloat` — анализ размера бинарника

---

## Практика (после Дней 57-59)

Применить паттерны к одному из предыдущих проектов: typestate, builder, "parse don't validate". Профилировать через `cargo flamegraph`.
