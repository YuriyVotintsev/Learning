# День 37: Основы тестирования

- `#[test]`, `#[cfg(test)]`, integration tests (папка `tests/`), `assert!`/`assert_eq!`/`assert_ne!`
- `#[should_panic]` — тестирование паник
- `#[ignore]` — пропуск медленных тестов, `cargo test -- --ignored`
- `cargo test` — запуск, фильтрация, `--nocapture` для вывода stdout
- Doc tests (код в `///` комментариях компилируется и тестируется)
- Тест-модуль: `#[cfg(test)] mod tests { use super::*; ... }`
- Test fixtures и helper-функции
