# День 60: Обзор экосистемы и распространение

## Обзор экосистемы (что использовать для чего)

- Web: `axum`, `actix-web` (≈ ASP.NET)
- HTTP client: `reqwest` (≈ `HttpClient`)
- ORM: `diesel`, `sqlx` (≈ EF Core, Dapper)
- Embedded DB: `rusqlite` — SQLite binding (≈ `Microsoft.Data.Sqlite`)
- Сериализация: `serde`
- CLI: `clap`
- Async: `tokio`
- Логирование: `tracing`
- Даты: `chrono`, `time`
- Итераторы: `itertools`
- Benchmarking: `criterion` (≈ BenchmarkDotNet)
- TUI: `ratatui` — терминальный UI (если интересно)
- WASM: `wasm-bindgen`, `wasm-pack` — компиляция Rust в WebAssembly (обзорно)

## Распространение

- `cargo install` — установка бинарников
- `cargo publish` — публикация на crates.io
- Cross-compilation — компиляция под другие платформы
- `cross` — утилита для упрощённой кросс-компиляции через Docker
