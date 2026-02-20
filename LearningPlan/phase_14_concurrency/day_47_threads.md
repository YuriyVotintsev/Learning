# День 47: Потоки, Send/Sync

- `std::thread::spawn`, `JoinHandle`
- `std::thread::scope` — scoped threads: спавн потоков с заимствованиями без `Arc` (стабильно с 1.63)
- `move` closures для передачи данных в поток
- `Send` и `Sync` marker traits — компилятор решает, что можно передавать
