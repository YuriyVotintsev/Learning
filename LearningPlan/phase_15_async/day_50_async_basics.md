# День 50: async/await, Future, tokio основы

- `async fn`, `.await`, `Future` trait (≈ `Task<T>`)
- Lazy futures — в отличие от C# Task, Rust Future ничего не делает пока не awaited
- Почему нужен внешний runtime (`tokio`, `async-std`)
- `tokio` — de facto стандарт: spawn, select, timeout, channels
- `#[tokio::main]` и `#[tokio::test]` — макросы для входной точки async и тестов
