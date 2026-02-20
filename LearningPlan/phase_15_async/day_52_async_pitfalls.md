# День 52: async pitfalls, async traits, cancellation

- Подводные камни: `Send` bounds, lifetime в async, `async` в trait'ах
- Нативные async trait'ы (стабильно с Rust 1.75): `async fn` в trait'ах напрямую; `async-trait` крейт для `dyn Trait` с async
- Cancellation: drop future = отмена. Отмена через `tokio::select!`, `AbortHandle`, или `tokio_util::CancellationToken`
- Backpressure в async: bounded channels, `Semaphore` для ограничения concurrency
