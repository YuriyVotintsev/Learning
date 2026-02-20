# День 51: tokio экосистема

- `tokio::spawn` vs `tokio::task::spawn_blocking` — async задачи vs CPU-bound работа
- `tokio::sync` — `Mutex`, `Semaphore`, `Notify`, `broadcast`, `oneshot`
- `tokio::fs`, `tokio::io` — async файловые операции и I/O
- `tokio::time` — `sleep`, `interval`, `timeout`
- `async` closures и `Stream` trait (≈ `IAsyncEnumerable<T>`)
- `tokio-stream` / `futures::stream` — адаптеры для `Stream`

> Async vs threads — когда что: async для I/O-bound задач (сеть, файлы), threads для CPU-bound задач. В Rust граница явная: `tokio::spawn` для async, `std::thread::spawn` / `tokio::spawn_blocking` для CPU-bound.
