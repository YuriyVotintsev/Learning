# День 39: Бенчмарки и линтинг

## Бенчмарки

- `cargo bench` и встроенные бенчмарки (nightly)
- `criterion` — стабильные бенчмарки (≈ BenchmarkDotNet)
- `divan` — альтернатива criterion с более простым API

## Линтинг

- `cargo clippy`, `cargo fmt`, `cargo clippy --fix` и `cargo fmt --check` — для CI
- `#[allow(...)]`, `#[deny(...)]`, `#[warn(...)]` — управление предупреждениями

---

## Практика (после Дней 37-39)

Добавить к библиотечному крейту из Фазы 9 интеграционные тесты, doc tests и snapshot-тесты через `insta`.
