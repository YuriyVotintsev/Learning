# День 2: rustup, editions, тулинг

- `rustup` — управление toolchains (`stable`/`nightly`/`beta`), установка компонентов (`clippy`, `rustfmt`)
- Editions: `2015`, `2018`, `2021`, `2024` — `edition` в `Cargo.toml` определяет синтаксические возможности (≈ `LangVersion` в `.csproj`)
- Тулинг: clippy, rustfmt, rust-analyzer
- clippy как обучающий инструмент — категории lint'ов: `clippy::pedantic`, `clippy::nursery`, `clippy::restriction`
- Отладка: breakpoints в RustRover/VS Code, `RUST_BACKTRACE=1`
