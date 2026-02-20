# День 29: I/O и файлы

- `std::fs` — `read_to_string`, `write`, `File::open`, `File::create`
- `std::path::Path` и `PathBuf` (≈ `System.IO.Path`)
- `std::io` traits: `Read`, `Write`, `BufRead`, `BufReader`, `BufWriter`
- `std::io::Error` и `ErrorKind` — стандартные I/O ошибки
- Идиома: `BufReader::new(file).lines()` для построчного чтения
- `std::process::Command` — запуск внешних процессов (≈ `System.Diagnostics.Process`)

---

## Практика (после Дня 29)

Чтение и парсинг JSON/TOML файла с обработкой ошибок. Переход на `anyhow` для бинарника. Использовать `BufReader` для чтения больших файлов.
