# План изучения Rust (для C# сеньора)

Пометки: **~** — похоже на C#, **!** — принципиально отличается, **★** — ключевая тема Rust

---

## Прогресс

- [x] День 1 — Cargo commands (new, build, run, check, test, add, watch)
- [ ] День 2 — rustup, editions, тулинг (clippy, rustfmt, rust-analyzer), отладка
- [ ] День 3 — Переменные, типы, функции (let, mut, shadowing, числа, bool, const/static)
- [ ] День 4 — Управление потоком, кортежи, массивы (if, loop, for, ranges, tuples, arrays, slices)
- [ ] День 5 — Коллекции и базовые строки (Vec, HashMap, HashSet, String/&str)
- [ ] День 6 — Debug, форматирование, ввод/вывод, базовое тестирование
- [ ] День 7 — Structs, impl, associated functions
- [ ] День 8 — Enums с данными, обзор Option
- [ ] День 9 — Pattern matching (match, if let, while let, guards, destructuring)
- [ ] День 10 — let-else, полезные макросы, never type
- [ ] День 11 — Ownership и move semantics
- [ ] День 12 — Borrowing и правила заимствования
- [ ] День 13 — Copy/Clone, Drop
- [ ] День 14 — Slice types, отсутствие наследования
- [ ] День 15 — Строки: String vs &str, UTF-8, конверсии
- [ ] День 16 — Эффективные строки, deref coercion, std::mem
- [ ] День 17 — Traits, supertraits, generics, trait bounds
- [ ] День 18 — Sized, impl Trait, derive macros
- [ ] День 19 — PartialEq/Eq, PartialOrd/Ord, Hash, Display
- [ ] День 20 — Default, From/Into, TryFrom/TryInto, обзор конверсий
- [ ] День 21 — Operator overloading, blanket implementations, marker traits
- [ ] День 22 — Orphan rule, associated types, trait objects, Fn traits
- [ ] День 23 — Lifetimes: концепция и elision rules
- [ ] День 24 — 'static, lifetime bounds, HRTB
- [ ] День 25 — Option<T>
- [ ] День 26 — Result<T, E>
- [ ] День 27 — Паника и восстановление
- [ ] День 28 — Свои типы ошибок, thiserror/anyhow
- [ ] День 29 — I/O и файлы
- [ ] День 30 — Closures и ownership
- [ ] День 31 — into_iter/iter/iter_mut, FromIterator
- [ ] День 32 — Адаптеры итераторов
- [ ] День 33 — Свои итераторы, ленивость, zero-cost, turbofish, collect
- [ ] День 34 — Модули, visibility, re-exports
- [ ] День 35 — Crates, workspace, зависимости
- [ ] День 36 — Cargo продвинутый, conditional compilation, документация
- [ ] День 37 — Основы тестирования
- [ ] День 38 — Продвинутое тестирование (rstest, nextest, insta, proptest, mockall)
- [ ] День 39 — Бенчмарки и линтинг
- [ ] День 40 — Box, Rc, Weak, Arc
- [ ] День 41 — Interior mutability (Cell, RefCell, Cow)
- [ ] День 42 — Trait objects и dispatch
- [ ] День 43 — Стандартные traits, deref coercion, newtype
- [ ] День 44 — HashMap entry, Pin, PhantomData, layout
- [ ] День 45 — serde, форматы, clap, tracing
- [ ] День 46 — Экосистема крейтов
- [ ] День 47 — Потоки, Send/Sync
- [ ] День 48 — Mutex, RwLock, atomics
- [ ] День 49 — Каналы, Rayon
- [ ] День 50 — async/await, Future, tokio основы
- [ ] День 51 — tokio экосистема
- [ ] День 52 — async pitfalls, async traits, cancellation
- [ ] День 53 — Structured concurrency, tower, graceful shutdown
- [ ] День 54 — Unsafe и FFI
- [ ] День 55 — Declarative macros (macro_rules!)
- [ ] День 56 — Procedural macros
- [ ] День 57 — Паттерны: builder, typestate, RAII, API design
- [ ] День 58 — Паттерны: parse don't validate, sealed traits, state machines
- [ ] День 59 — Производительность и инструменты
- [ ] День 60 — Обзор экосистемы и распространение
- [ ] День 61 — Финальный проект

---

## Структура

| Фаза | Тема | Дни | Папка |
|------|------|-----|-------|
| 1 | Окружение и базовый синтаксис ~ | 1–6 | [phase_01_syntax](phase_01_syntax/) |
| 2 | Составные типы и pattern matching | 7–10 | [phase_02_types_matching](phase_02_types_matching/) |
| 3 | Ownership и строки ★! | 11–16 | [phase_03_ownership](phase_03_ownership/) |
| 4 | Traits и обобщения ~★ | 17–22 | [phase_04_traits](phase_04_traits/) |
| 5 | Lifetimes ★! | 23–24 | [phase_05_lifetimes](phase_05_lifetimes/) |
| 6 | Option/Result и обработка ошибок ★! | 25–28 | [phase_06_error_handling](phase_06_error_handling/) |
| 7 | I/O и файлы | 29 | [phase_07_io](phase_07_io/) |
| 8 | Closures и итераторы ~ | 30–33 | [phase_08_closures_iterators](phase_08_closures_iterators/) |
| 9 | Модули и структура проекта | 34–36 | [phase_09_modules](phase_09_modules/) |
| 10 | Тестирование | 37–39 | [phase_10_testing](phase_10_testing/) |
| 11 | Smart pointers ★ | 40–41 | [phase_11_smart_pointers](phase_11_smart_pointers/) |
| 12 | Trait objects и продвинутые типы ★ | 42–44 | [phase_12_trait_objects](phase_12_trait_objects/) |
| 13 | Сериализация и экосистема ~ | 45–46 | [phase_13_serde_ecosystem](phase_13_serde_ecosystem/) |
| 14 | Многопоточность ★! | 47–49 | [phase_14_concurrency](phase_14_concurrency/) |
| 15 | Async/Await ★ | 50–53 | [phase_15_async](phase_15_async/) |
| 16 | Unsafe и FFI *(опционально)* | 54 | [phase_16_unsafe_ffi](phase_16_unsafe_ffi/) |
| 17 | Макросы *(опционально)* | 55–56 | [phase_17_macros](phase_17_macros/) |
| 18 | Идиоматичные паттерны | 57–59 | [phase_18_patterns](phase_18_patterns/) |
| 19 | Финальный проект и экосистема | 60–61 | [phase_19_final](phase_19_final/) |

## Справочные материалы

- [Частые ошибки C#-разработчика](reference/common_mistakes.md)
- [Полезные команды cargo](reference/cargo_commands.md)
- [Дополнительные коллекции](reference/collections.md)
- [Рекомендуемые ресурсы](reference/resources.md)
