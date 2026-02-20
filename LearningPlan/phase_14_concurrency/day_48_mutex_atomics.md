# День 48: Mutex, RwLock, atomics

- `Mutex<T>`, `RwLock<T>` + `Arc<T>` — shared state
- `Arc<Mutex<T>>` — стандартный паттерн для shared mutable state между потоками (≈ `lock` + shared object в C#)
- Poisoned mutex — что это и как обрабатывать
- `parking_lot` — популярная альтернатива `std::sync::Mutex`/`RwLock`: не poisoning, меньше размер, лучше производительность
- `std::sync::atomic` — атомарные типы (`AtomicBool`, `AtomicUsize`, `Ordering`)
- `OnceLock`, `LazyLock` — lazy initialization в многопоточном контексте (≈ `Lazy<T>` в C#)
