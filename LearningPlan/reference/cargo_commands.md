# Полезные команды cargo

```bash
cargo new project_name          # создать новый проект
cargo init                      # инициализировать в текущей директории
cargo build                     # собрать (debug)
cargo build --release           # собрать (release, с оптимизациями)
cargo run                       # собрать и запустить
cargo run -- args               # запустить с аргументами
cargo check                     # проверить без компиляции (быстрее build)
cargo test                      # запустить тесты
cargo test test_name            # запустить конкретный тест
cargo test -- --nocapture       # показать stdout в тестах
cargo clippy                    # линтинг
cargo fmt                       # форматирование кода
cargo doc --open                # сгенерировать и открыть документацию
cargo add crate_name            # добавить зависимость
cargo remove crate_name         # удалить зависимость
cargo update                    # обновить зависимости (в рамках SemVer)
cargo tree                      # дерево зависимостей
cargo bench                     # запустить бенчмарки
cargo clean                     # очистить target/
RUST_BACKTRACE=1 cargo run      # с backtrace при панике
```
