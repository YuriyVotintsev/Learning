# День 53: Structured concurrency, tower, graceful shutdown

- `Pin<T>` в контексте async — почему Future должен быть pinned для poll
- Structured concurrency: `JoinSet`, `tokio::select!`
- `futures` крейт: `join!`, `try_join!`, `select!`, `FuturesUnordered`
- `tower` — middleware layer для async сервисов (обзорно): `Service` trait, `Layer`
- Graceful shutdown паттерн: `tokio::signal::ctrl_c()` + `tokio::select!` + shutdown channel

---

## Практика (после Дней 50-53)

HTTP-клиент на `reqwest` + `tokio` — параллельные запросы к API через `JoinSet`, обработка ошибок, таймауты. Использовать `spawn_blocking` для CPU-bound обработки. Реализовать graceful shutdown.

- *Промежуточное упражнение:* простой async таймер — несколько задач с `tokio::time::sleep`, `tokio::select!` для выбора первой завершившейся.
