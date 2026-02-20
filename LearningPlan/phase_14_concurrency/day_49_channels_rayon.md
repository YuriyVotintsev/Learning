# День 49: Каналы, Rayon

- `Condvar` — conditional variable для ожидания условий (≈ `Monitor.Wait/Pulse`)
- `Barrier` — точка синхронизации для группы потоков
- Channels: `std::sync::mpsc` (≈ `Channel<T>` в C#)
- `crossbeam` — продвинутые примитивы: MPMC channels, `SegQueue`, `ArrayQueue`, lock-free структуры
- `std::sync::mpsc` vs `crossbeam::channel` vs `tokio::sync::mpsc` — три разных channel API
- Паттерн "shared nothing" — передача данных через каналы вместо shared state
- `Rayon` — параллелизм данных без боли (≈ `Parallel.ForEach`). `.par_iter()`, `.par_bridge()`
- Thread-local storage: `thread_local!` macro

---

## Практика (после Дней 47-49)

**На выбор:**
- **Многопоточный файловый поиск** (аналог ripgrep в миниатюре) — spawn, Arc+Mutex, channels для результатов. Попробовать `std::thread::scope` как альтернативу. Использовать `walkdir` для обхода директорий.
- **Producer-consumer** — несколько producer-потоков генерируют данные, consumer-потоки обрабатывают через каналы.
- *Бонус:* реализовать одну задачу через `Arc<Mutex<T>>` и через channels — сравнить.
- *Промежуточное упражнение:* параллельная сортировка через `Rayon` с бенчмарком через `criterion`.
