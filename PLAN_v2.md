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

## Фаза 1 — Окружение и базовый синтаксис ~
Настроить рабочее окружение, привыкнуть к синтаксису. Много знакомого из C#.

### День 1: Cargo commands

- Cargo basics: `new`, `build`, `run`, `check`, `test` (≈ `dotnet` CLI)
- `cargo add` — добавление зависимостей из командной строки (≈ `dotnet add package`). Стабильно с Rust 1.62
- `cargo-watch` — автоматическая перекомпиляция при изменениях (≈ `dotnet watch`). Альтернатива: `bacon` — более современный и удобный

### День 2: rustup, editions, тулинг

- `rustup` — управление toolchains (`stable`/`nightly`/`beta`), установка компонентов (`clippy`, `rustfmt`)
- Editions: `2015`, `2018`, `2021`, `2024` — `edition` в `Cargo.toml` определяет синтаксические возможности (≈ `LangVersion` в `.csproj`)
- Тулинг: clippy, rustfmt, rust-analyzer
- clippy как обучающий инструмент — категории lint'ов: `clippy::pedantic`, `clippy::nursery`, `clippy::restriction`
- Отладка: breakpoints в RustRover/VS Code, `RUST_BACKTRACE=1`

### День 3: Переменные, типы, функции

- `let`, `mut`, shadowing, типы данных, функции
- Числовые типы: `i8`–`i128`/`isize`, `u8`–`u128`/`usize`, `f32`/`f64` — нет неявных приведений между числовыми типами (в Rust нужен явный `as`). `usize` — основной тип для индексов и длин
- `bool` — не приводится к числам неявно (в Rust `bool as i32`)
- `const` и `static` (≈ `const` и `static readonly` в C#)
- Блочные выражения — всё возвращает значение: `let x = { ... };` (нет аналога в C#)

### День 4: Управление потоком, кортежи, массивы

- `if`, `loop`, `while`, `for`, ranges — `if` как выражение. `loop` с `break value` — цикл, возвращающий значение
- `Range` типы как объекты: `Range`, `RangeInclusive`, `RangeFull`
- Tuples, arrays, slices
- `type` aliases (≈ `using` alias в C#, но полноценнее)

### День 5: Коллекции и базовые строки

- `Vec<T>`, `HashMap<K,V>`, `HashSet<T>` — базовые коллекции
- Базовые методы `String`/`&str`: `.len()`, `.is_empty()`, `.contains()`, `.trim()`, `.split()`, `.starts_with()`, `.ends_with()`, `.replace()`

> `String` vs `&str` — первый сюрприз. На этом этапе достаточно знать: `String` — владеющая строка (как `string` в C#), `&str` — ссылка на строковые данные. Полное понимание придёт в Фазе 3 с ownership.

### День 6: Debug, форматирование, ввод/вывод, базовое тестирование

- `#[derive(Debug)]`, `println!("{:?}")`, `dbg!` — дебаг с первого дня. `dbg!()` возвращает значение — можно вставлять в цепочки
- `Display` vs `Debug` — два способа вывода
- `println!`, форматирование (`{}`, `{:?}`, `{:#?}`, `{:.2}`, именованные аргументы `{name}`)
- Ввод: `std::io::stdin()`, `read_line()`, парсинг через `.parse::<T>()` (turbofish `::<>`)
- **Базовое тестирование с первого дня**: `#[test]`, `assert_eq!`, `assert_ne!`, `assert!` — писать тесты сразу, не откладывая

> `parse()` возвращает `Result` — тут впервые встретится обработка ошибок. Пока достаточно знать `.unwrap()` и `.expect("msg")`. Предпочитайте `.expect("описание")` — при панике сообщение покажет контекст. `fn main() -> Result<(), Box<dyn std::error::Error>>` позволяет использовать `?` в main.

> Макросы вроде `vec![]`, `println!`, `format!` — используются с первого дня. Пока достаточно знать, что `!` означает вызов макроса, а не функции.

**Практика (на выбор):** (актуально после Дней 1-6)
- **CLI-калькулятор или конвертер единиц** — ввод/вывод, парсинг, match, числовые типы и приведения. Обязательно: написать хотя бы 3-5 тестов через `#[test]`.
- **Игра "Угадай число"** — `rand` крейт (первый опыт с `cargo add`), циклы, ввод/вывод, `match`/`cmp`. Классическое упражнение из The Rust Book.

## Фаза 2 — Составные типы и pattern matching
Ключевые отличия от C#: `enum` с данными и мощный pattern matching.

### День 7: Structs, impl, associated functions

- Tuple structs: `struct Meters(f64)` — newtype pattern (zero-cost обёртка для type safety)
- `struct`, `enum`, `impl` — методы для обоих (в C# нет `impl` для enum). Методы на `enum` — мощная замена иерархиям классов
- Associated functions vs methods: `fn new() -> Self` vs `fn method(&self)` (≈ конструктор vs метод экземпляра)
- Несколько `impl` блоков для одного типа (≈ `partial class`)

### День 8: Enums с данными, обзор Option

- `enum` с данными (≈ discriminated unions): кортежные варианты `Variant(T)`, struct-варианты `Variant { field: T }`, unit-варианты `Variant`
- `Option<T>` — обзорно: возвращается из `HashMap::get`, `Vec::first`, `Iterator::next`. Подробно в Фазе 6

> `Option` и `Result` — это обычные enum-ы Rust, а не магия языка. `enum Option<T> { Some(T), None }` и `enum Result<T, E> { Ok(T), Err(E) }`. Оператор `?` — синтаксический сахар. Nullable types и exceptions заменены обычными типами данных.

> `impl Trait` нельзя использовать в `let`-привязках: `let x: impl Foo = ...` не работает. Тип переменной всегда конкретный, выводится компилятором. `impl Trait` — только в аргументах и возвратах функций.

### День 9: Pattern matching

- Pattern matching (`match`, `if let`, `while let`, guards, destructuring, `_` wildcard)
- Or-patterns: `A | B => ...` — несколько паттернов в одной ветке
- Exhaustive `match` — компилятор требует покрыть ВСЕ варианты (в C# `switch` не обязывает)
- `match` на числовых диапазонах: `1..=5 => ...`
- Деструктуризация в `let`, `for`, аргументах функций: `let (x, y) = tuple;`, `for (i, val) in iter.enumerate()`

### День 10: let-else, полезные макросы, never type

- `let-else`: `let Some(x) = val else { return; };` — ранний выход без вложенности (стабильно с 1.65)
- `todo!()`, `unimplemented!()`, `unreachable!()` — макросы для инкрементальной разработки
- `matches!(value, pattern)` — макрос для проверки паттерна, возвращает `bool`. Удобнее `if let` когда не нужно извлекать данные
- Never type `!` — обзорно: тип функций, которые не возвращают (`panic!`, бесконечный `loop`)

> Числовые приведения: привычка к implicit conversions из C# (`int` -> `long`) будет мешать. В Rust все приведения явные через `as` или `From`/`Into`.

**Практика:** (актуально после Дней 7-10) Расширить проект из Фазы 1 — добавить `enum` для типов операций/данных, использовать `match` повсюду, деструктуризацию, `if let`. Покрыть тестами.

## Фаза 3 — Ownership и строки ★!
Самое важное отличие от C#. Нет GC, нет null. Каждое значение имеет ровно одного владельца.

### День 11: Ownership и move semantics

- Stack vs Heap — зачем это знать в Rust (в C# об этом можно не думать)
- Ownership, move semantics
- Move при передаче в функцию и возврат из функции — почему нельзя вернуть ссылку на локальную переменную
- Temporary values и dangling references — типичные ошибки новичков

### День 12: Borrowing и правила заимствования

- Borrowing: `&T` (shared) и `&mut T` (exclusive)
- Правила заимствования: один `&mut` ИЛИ много `&`, но не оба
- NLL (Non-Lexical Lifetimes) — borrow живёт до последнего использования, а не до конца scope

### День 13: Copy/Clone, Drop

- `Copy` vs `Clone` (≈ value type vs deep copy)
- Какие типы `Copy`: все примитивы (`i32`, `f64`, `bool`, `char`), кортежи из `Copy`-типов, `&T`. Какие не `Copy`: `String`, `Vec<T>`, любой тип с heap-аллокацией
- Стратегия: `.clone()` / `.to_owned()` как осознанный приём — не стесняться клонировать на этапе обучения
- `Drop` trait — вызывается при выходе из scope (≈ `IDisposable.Dispose()`, но автоматически)

### День 14: Slice types, отсутствие наследования

- Slice types: `&[T]`, `&str`
- ! Нет наследования классов — в Rust используются composition + trait'ы + enum'ы

> Базовые итераторы (`for item in &vec`, `.iter()`, `.into_iter()`) неизбежно появятся при работе с коллекциями. На этом этапе достаточно использовать `for` и знать о существовании `.iter()`.

### День 15: Строки: String vs &str, UTF-8, конверсии

- `String` vs `&str` — кто чем владеет, когда что использовать
- UTF-8 по умолчанию — `.chars()` vs `.bytes()` vs `.grapheme_clusters()` (unicode-segmentation)
- Невозможность индексации строк: `s[0]` не работает — и почему это правильно
- Преобразования: `.to_string()`, `.to_owned()`, `String::from()`, `.as_str()`

### День 16: Эффективные строки, deref coercion, std::mem

- Эффективное построение строк: `.push_str()`, `String::with_capacity()`, `write!()` макрос (≈ `StringBuilder`)
- Deref coercion для строк: `&String` автоматически становится `&str`
- `format!()` — для конкатенации строк (вместо `+`)
- `OsString`/`OsStr`, `CString`/`CStr` — обзорно, для работы с ОС и FFI
- `std::mem` утилиты: `mem::swap`, `mem::replace`, `mem::take` — полезные функции при работе с ownership

**Практика:** (актуально после Дней 11-16) Простой текстовый парсер (CSV/INI). Парсинг из файла (`std::fs::read_to_string`) — много работы со строками и ссылками, ownership проявится во всей красе.
- *Эксперимент 1:* попробовать хранить ссылки на строки в структуре — осознанно столкнуться с проблемой lifetimes и понять, почему компилятор это запрещает.
- *Эксперимент 2:* сначала реализовать парсер на `&str` (столкнуться с lifetime-ошибками), потом переделать на `String` — прочувствовать разницу между owned и borrowed данными.
- *Тесты:* покрыть парсер юнит-тестами — проверка корректного парсинга, пустого ввода, некорректного формата.

## Фаза 4 — Traits и обобщения ~★
Traits знакомы по интерфейсам, но система типов мощнее.

### День 17: Traits, supertraits, generics

- Traits (≈ интерфейсы + extension methods + operator overloading)
- Supertraits: `trait B: A` — требование реализации trait A для реализации B (≈ `interface B : A` в C#)
- Generics + trait bounds (`T: Display + Clone`), `where` clauses

### День 18: Sized, impl Trait, derive macros

- `Sized` trait — по умолчанию все generics `T: Sized`; `?Sized` снимает ограничение
- `impl Trait` в аргументах и возвратах
- `-> impl Trait` vs `-> Box<dyn Trait>` — static vs dynamic dispatch при возврате из функций
- Derive macros (`#[derive(Debug, Clone, PartialEq)]`)

### День 19: PartialEq/Eq, PartialOrd/Ord, Hash, Display

- `PartialEq`/`Eq` и `PartialOrd`/`Ord` — зачем два уровня: `f64` реализует `PartialEq`, но не `Eq` (NaN != NaN)
- `Hash` trait — необходим для ключей `HashMap`/`HashSet`; `#[derive(Hash)]`
- Реализация `Display` для своих типов (≈ `ToString()` в C#)
- Прочие `std::fmt` traits: `Binary`, `LowerHex`, `UpperHex`, `Octal`

### День 20: Default, From/Into, TryFrom/TryInto, обзор конверсий

- `Default` trait (≈ конструктор без параметров, `default(T)`)
- `From`/`Into` — идиоматичные конверсии между типами
- `TryFrom`/`TryInto` — fallible конверсии, возвращают `Result`

**Конверсии — единая картина:**
- `as` — примитивное приведение типов (числа, указатели), может потерять данные
- `From`/`Into` — infallible конверсии
- `TryFrom`/`TryInto` — fallible конверсии
- `AsRef`/`AsMut` — дешёвые ref-to-ref конверсии (подробнее в Фазе 12)
- Когда что использовать — практические правила

### День 21: Operator overloading, blanket implementations, marker traits

- Operator overloading через `std::ops` traits (`Add`, `Mul`, `Index`, и т.д.)
- Blanket implementations — `impl<T: Display> ToString for T`
- Marker traits: `Copy`, `Send`, `Sync`, `Sized`, `Unpin` — обзорно

### День 22: Orphan rule, associated types, trait objects, Fn traits

- Orphan rule: нельзя реализовать чужой trait для чужого типа — обход через Newtype
- Associated types в trait'ах (обзорно) — `Iterator` как пример: `type Item`
- Trait objects (`dyn Trait`) — динамический dispatch, когда нужен (подробнее в Фазе 12)
- `Fn`/`FnMut`/`FnOnce` — три closure trait'а; полная картина с closures — в Фазе 8

**Практика:** (актуально после Дней 17-22) Библиотека валидации (validate email, URL, и т.п.) — свои trait'ы, generics, конверсии через `From`/`TryFrom`. Бонус: trait с associated type (например, `type Error`).
- *Подсказка:* реализовать trait для чужого типа (например, `Display` для `Vec<T>`) — столкнуться с orphan rule. Решить через newtype wrapper.

## Фаза 5 — Lifetimes ★!
Продолжение ownership. Компилятор следит, чтобы ссылки не пережили данные.

### День 23: Lifetimes: концепция и elision rules

- Lifetimes (`'a`) — сначала elision rules (неявные), потом явные
- Lifetime elision rules: 3 правила компилятора для автоматического вывода lifetimes (знать, когда можно опустить `'a`)
- Lifetime elision в `impl` блоках — отдельный набор правил
- Когда lifetime нужен явно: структуры с ссылками, несколько ссылочных параметров

### День 24: 'static, lifetime bounds, HRTB

- `'static` lifetime — два значения: `&'static str` (данные, живущие вечно — строковые литералы) и `T: 'static` (тип не содержит нестатических ссылок — важно для `thread::spawn` и `tokio::spawn`)
- Lifetime bounds на generics (`T: 'a`) — обзорно
- HRTB (Higher-Ranked Trait Bounds): `for<'a>` — обзорно; достаточно узнавать синтаксис при чтении кода
- Lifetimes — тема, к которой придётся возвращаться. Достаточно понять базу, глубина придёт с практикой

**Практика:** (актуально после Дней 23-24) Упражнения на lifetimes:
- Написать функцию, принимающую две `&str` и возвращающую более длинную — понять, зачем компилятор требует lifetime annotation.
- Написать структуру `Excerpt<'a>` с `&'a str` полем — прочувствовать lifetimes в типах данных.
- Вернуться к парсеру из Фазы 3 и попробовать хранить `&str` ссылки в структурах с lifetime annotations.

## Фаза 6 — Option/Result и обработка ошибок ★!
Совсем другая философия. Нет exceptions — ошибки в типах.

### День 25: Option<T>

- `Option<T>` — замена null. `Some(x)` / `None`
- Комбинаторы `Option`: `.map()`, `.and_then()`, `.unwrap_or()`, `.unwrap_or_default()`, `.filter()`, `.zip()`, `.flatten()`, `.as_ref()`, `.as_deref()`
- `Option` и pattern matching — `if let Some(x)`, `while let`
- `let-else`: `let Some(x) = val else { return; };` — ранний выход без вложенности

### День 26: Result<T, E>

- `Result<T, E>` — замена try/catch. `Ok(x)` / `Err(e)`
- Комбинаторы `Result`: `.map()`, `.and_then()`, `.unwrap_or_else()`, `.map_err()`, `.or_else()`, `.ok()`, `.inspect()`, `.inspect_err()`
- Оператор `?` для propagation (≈ `?.` но для ошибок)
- `?` в `main()`: `fn main() -> Result<(), Box<dyn Error>>`

### День 27: Паника и восстановление

- `panic!` vs recoverable errors — когда что
- Когда `unwrap()`/`expect()` допустимо (тесты, прототипы, инварианты)
- `expect()` предпочтительнее `unwrap()` — при панике сообщение показывает контекст
- `std::panic::catch_unwind` — перехват паник (обзорно; используется в FFI boundaries и thread pools)

### День 28: Свои типы ошибок, thiserror/anyhow

- Custom error enum с вариантами для каждого типа ошибки
- Error conversion через `From` trait
- `Box<dyn Error>` vs конкретные типы — `Box<dyn Error>` стирает конкретный тип ошибки (≈ `catch (Exception)`)
- `thiserror` — derive для error types (для библиотек)
- `anyhow` — erasure для error types (для приложений)
- `thiserror` vs `anyhow` — когда что: `thiserror` для библиотек, `anyhow` для бинарников
- `miette` — альтернатива для CLI с красивым диагностическим выводом ошибок

**Практика:** (актуально после Дней 25-28) Переработать парсер из Фазы 3 — заменить `.unwrap()` на полноценную обработку ошибок. Свои типы ошибок через `thiserror`, `?` повсюду.

## Фаза 7 — I/O и файлы
Работа с файловой системой, потоками ввода-вывода и внешними процессами.

### День 29: I/O и файлы

- `std::fs` — `read_to_string`, `write`, `File::open`, `File::create`
- `std::path::Path` и `PathBuf` (≈ `System.IO.Path`)
- `std::io` traits: `Read`, `Write`, `BufRead`, `BufReader`, `BufWriter`
- `std::io::Error` и `ErrorKind` — стандартные I/O ошибки
- Идиома: `BufReader::new(file).lines()` для построчного чтения
- `std::process::Command` — запуск внешних процессов (≈ `System.Diagnostics.Process`)

**Практика:** (актуально после Дня 29) Чтение и парсинг JSON/TOML файла с обработкой ошибок. Переход на `anyhow` для бинарника. Использовать `BufReader` для чтения больших файлов.

## Фаза 8 — Closures и итераторы ~
Знакомо по LINQ, но замыкания привязаны к ownership.

### День 30: Closures и ownership

- Closures: `Fn`, `FnMut`, `FnOnce` — три trait'а, привязка к ownership
- `move` keyword в closures — принудительный захват по значению
- Когда closure делает move, когда borrow
- Возврат closures из функций: `-> impl Fn(...)` для одного типа, `-> Box<dyn Fn(...)>` для динамического

> Комбинаторы `Option`/`Result` из Фазы 6 (`.map()`, `.and_then()`) — это closures в действии.

### День 31: into_iter/iter/iter_mut, FromIterator

- `into_iter()` vs `iter()` vs `iter_mut()` — ownership опять
- `FromIterator` trait — как работает `.collect()` под капотом

### День 32: Адаптеры итераторов

- Iterators и адаптеры: `.map`, `.filter`, `.fold`, `.collect`, `.enumerate`, `.zip`, `.flat_map`, `.take`, `.skip`, `.chain`, `.peekable()`, `.inspect()`
- Терминальные адаптеры: `.sum()`, `.min()`/`.max()`, `.count()`, `.any()`/`.all()`, `.find()`, `.position()`
- Адаптеры для слайсов: `.windows()`, `.chunks()`, `.split()`

### День 33: Свои итераторы, ленивость, zero-cost, turbofish, collect

- `Iterator` trait, свои итераторы
- `Iterator::by_ref()` — заимствование итератора для частичного потребления
- Ленивость (≈ LINQ) — цепочка выполняется только при `.collect()` / `for`
- Zero-cost abstractions — в отличие от LINQ, итераторы в Rust не имеют runtime overhead
- Turbofish (`::<>`) — особенно важен при `.collect::<Vec<_>>()` и `.parse::<i32>()`
- `.collect()` в разные типы: `Vec<T>`, `HashMap<K,V>`, `String`, `HashSet<T>`, `BTreeMap`, и даже `Result<Vec<T>, E>`

**Практика:** (актуально после Дней 30-33) Обработка текстового лога — на входе лог-файл с временными метками и уровнями (INFO/WARN/ERROR), на выходе: фильтрация по уровню, подсчёт ошибок по часам, топ-N самых частых сообщений. Всё через iterator chains без промежуточных коллекций.

## Фаза 9 — Модули и структура проекта
Аналог NuGet + solution structure. Cargo мощнее MSBuild.

### День 34: Модули, visibility, re-exports

- Modules: `mod`, `pub`, `pub(crate)`, `pub(super)`, `pub(in path)`, `use`, файловая структура
- Visibility по умолчанию — private. `pub(crate)` ≈ C# `internal`
- Re-exports: `pub use` — формирование публичного API модуля

### День 35: Crates, workspace, зависимости

- Crates: lib vs bin, `Cargo.toml`
- Workspace (≈ solution с несколькими проектами)
- Dependencies, features, dev-dependencies
- `cargo add` / `cargo remove` — управление зависимостями из CLI
- Семантическое версионирование (SemVer): `^`, `~`, `=` — как работает разрешение зависимостей

### День 36: Cargo продвинутый, conditional compilation, документация

- Профили сборки: `[profile.dev]` / `[profile.release]` — оптимизации, debug info, overflow checks
- Conditional compilation: `#[cfg(...)]`, `cfg!()`, `#[cfg_attr(...)]`, feature flags
- `#[cfg(target_os = "...")]` — кроссплатформенная компиляция
- `build.rs` — build scripts (≈ MSBuild pre-build events)
- Edition 2024 особенности (обзорно): `use<>` для precise capturing, строже `unsafe` блоки
- `examples/` директория — исполняемые примеры в крейте (`cargo run --example name`)
- Документация: `///` и `//!`, `cargo doc --open`, примеры кода в документации (выполняются как тесты)

**Практика:** (актуально после Дней 34-36) Рефакторинг CSV/INI парсера из Фазы 3 в библиотечный крейт с публичным API, разделением на модули. Добавить feature flags. Написать пример в `examples/`.

## Фаза 10 — Тестирование
Полная картина тестирования в Rust.

### День 37: Основы тестирования

- `#[test]`, `#[cfg(test)]`, integration tests (папка `tests/`), `assert!`/`assert_eq!`/`assert_ne!`
- `#[should_panic]` — тестирование паник
- `#[ignore]` — пропуск медленных тестов, `cargo test -- --ignored`
- `cargo test` — запуск, фильтрация, `--nocapture` для вывода stdout
- Doc tests (код в `///` комментариях компилируется и тестируется)
- Тест-модуль: `#[cfg(test)] mod tests { use super::*; ... }`
- Test fixtures и helper-функции

### День 38: Продвинутое тестирование

- `rstest` — параметризованные тесты и fixtures (≈ `[Theory]`/`[InlineData]` в xUnit)
- `cargo-nextest` — более быстрый test runner (де-факто стандарт в серьёзных проектах)
- `insta` — snapshot testing: записывает эталонный вывод в файл и сравнивает. `cargo insta review` для интерактивного принятия
- `proptest` / `quickcheck` — property-based testing (обзорно)
- `mockall` — мокирование trait'ов (обзорно)

### День 39: Бенчмарки и линтинг

**Бенчмарки:**
- `cargo bench` и встроенные бенчмарки (nightly)
- `criterion` — стабильные бенчмарки (≈ BenchmarkDotNet)
- `divan` — альтернатива criterion с более простым API

**Линтинг:**
- `cargo clippy`, `cargo fmt`, `cargo clippy --fix` и `cargo fmt --check` — для CI
- `#[allow(...)]`, `#[deny(...)]`, `#[warn(...)]` — управление предупреждениями

**Практика:** (актуально после Дней 37-39) Добавить к библиотечному крейту из Фазы 9 интеграционные тесты, doc tests и snapshot-тесты через `insta`.

## Фаза 11 — Smart pointers ★
Аллокация на куче, разделённое владение, interior mutability.

### День 40: Box, Rc, Weak, Arc

- `Box<T>` — аллокация на куче, рекурсивные типы
- `Box<str>` и `Box<[T]>` — экономия памяти по сравнению с `String` и `Vec<T>` (на одно поле `capacity` меньше)
- `Rc<T>` — reference counting (≈ shared_ptr, нет в C# т.к. GC)
- `Weak<T>` — слабые ссылки для разрыва циклов в `Rc`
- `Arc<T>` — atomic Rc для многопоточности
- `Rc<RefCell<T>>` — стандартная комбинация для shared mutable state в однопоточном коде (≈ обычная ссылка на объект в C#)

> Рекурсия в Rust: нет гарантии TCO (tail call optimization), стек ограничен (~8 MB). Для глубоких рекурсий использовать итерацию или `Box`.

### День 41: Interior mutability (Cell, RefCell, Cow)

- `RefCell<T>` — interior mutability, runtime borrow checking
- `Cell<T>` — interior mutability для `Copy` типов (без runtime borrow check)
- `Cow<'a, T>` — clone-on-write, оптимизация строк и не только
- `Cow<'a, str>` на практике — функция принимает и `&str`, и `String`, клонирует только при необходимости

**Interior mutability как паттерн:**
- Общая идея: мутировать данные через shared reference (`&T`)
- `Cell<T>` — для `Copy` типов, zero-cost
- `RefCell<T>` — для любых типов, runtime borrow checking, паника при нарушении
- `Mutex<T>` (Фаза 14) — потокобезопасный аналог `RefCell`
- `RwLock<T>` (Фаза 14) — потокобезопасный аналог с разделением read/write
- Когда interior mutability оправдана: кеши, счётчики, observer pattern

**Практика:** (актуально после Дней 40-41) Дерево (AST или DOM) на `Box`/`Rc`/`Weak`, обход через итераторы. Реализация `Display` для красивого вывода дерева.

## Фаза 12 — Trait objects и продвинутые типы ★

### День 42: Trait objects и dispatch

**Trait objects и dispatch:**
- Trait objects (`dyn Trait`) vs static dispatch (`impl Trait`) — trade-offs, vtable
- Object safety — какие trait'ы можно использовать как `dyn Trait`
- Enum dispatch vs `dyn Trait` — когда варианты известны заранее, `enum` быстрее (нет vtable). Правило: закрытый набор -> enum, расширяемый набор -> `dyn Trait`
- Associated types в trait'ах (≈ generic параметр, но фиксированный при реализации)

### День 43: Стандартные traits, deref coercion, newtype

**Стандартные trait'ы и паттерны:**
- `Deref`/`DerefMut`, `Drop`, `From`/`Into`, `TryFrom`/`TryInto`, `AsRef`/`AsMut`
- `Borrow`/`ToOwned` — обобщение `&str`/`String`, `&[T]`/`Vec<T>` (важно для `Cow` и `HashMap::get`)
- `Deref` coercion — почему `&String` автоматически становится `&str`
- Newtype pattern (обёртка для type safety: `struct UserId(u64)`) — обход orphan rule, zero-cost
- Продвинутый pattern matching: `@` bindings, nested patterns

### День 44: HashMap entry, Pin, PhantomData, layout

**Продвинутые типы:**
- `HashMap::entry()` API — `or_insert`, `or_insert_with`, `and_modify`. `BTreeMap` имеет идентичный entry API
- `HashMap` и Hasher: по умолчанию `SipHash` (защита от HashDoS), для performance `ahash`/`FxHashMap`
- `Pin<T>` — зачем нужен: самоссылающиеся структуры, основа для `Future`. Концептуальное понимание
- `PhantomData<T>` — маркерный тип для lifetimes и generics без хранения данных (обзорно)
- `enum` size/layout и niche optimization: `Option<Box<T>>` имеет тот же размер, что и `Box<T>`
- `#[repr(C)]`, `#[repr(u8)]`, `#[repr(transparent)]` — контроль layout'а

**Практика:** (актуально после Дней 42-44) Расширить дерево из Фазы 11 — использовать `Entry` API для построения индекса узлов. Реализовать trait object для обхода дерева разными стратегиями (enum dispatch vs `dyn Trait`).

## Фаза 13 — Сериализация и экосистема
~ `serde` — фундаментальный крейт, аналог `System.Text.Json` / `Newtonsoft.Json`.

> Фаза 13 — утилитарная, не блокирует последующие фазы. Можно проходить параллельно с Фазой 14 или после неё, подключая нужные крейты по мере необходимости.

### День 45: serde, форматы, clap, tracing

- `serde` — `Serialize`/`Deserialize` derive macros
- `serde_json`, `toml`, `serde_yaml` — форматы
- Атрибуты: `#[serde(rename)]`, `#[serde(default)]`, `#[serde(skip)]`, `#[serde(flatten)]`, `#[serde(tag)]`, `#[serde(untagged)]`
- Кастомная сериализация
- `clap` — парсинг аргументов CLI (≈ `System.CommandLine`)
- `tracing` / `log` — логирование (≈ `ILogger` / `Serilog`)
- `tracing` vs `log`: `log` — простой, `tracing` — structured logging + spans + async-aware

### День 46: Экосистема крейтов

- `regex` — регулярные выражения
- `chrono` / `time` — дата и время (≈ `DateTime`, `TimeSpan`)
- `rand` — генерация случайных чисел (≈ `System.Random`)
- `itertools` — расширенные итераторы: `.tuple_windows()`, `.group_by()`, `.sorted()`, `.unique()`
- `strum` — derive-макросы для enum: `Display`, `EnumString`, `EnumIter`
- `derive_more` — derive-макросы для стандартных trait'ов (`Display`, `From`, `Into`, `Add`)
- `reqwest` (sync) — HTTP-клиент без async (≈ `HttpClient`); async-версия будет в Фазе 15
- `uuid` — генерация и парсинг UUID (≈ `System.Guid`)
- `dotenvy` — переменные окружения из `.env` файла
- `std::env` — работа с переменными окружения
- `bytes` — эффективная работа с байтовыми буферами

**Практика:** (актуально после Дней 45-46) CLI-утилита с `clap` для чтения конфигурации из TOML, обработки данных и вывода в JSON. Логирование через `tracing`.

## Фаза 14 — Многопоточность ★!
Compile-time гарантии отсутствия data races. "Fearless concurrency".

### День 47: Потоки, Send/Sync

- `std::thread::spawn`, `JoinHandle`
- `std::thread::scope` — scoped threads: спавн потоков с заимствованиями без `Arc` (стабильно с 1.63)
- `move` closures для передачи данных в поток
- `Send` и `Sync` marker traits — компилятор решает, что можно передавать

### День 48: Mutex, RwLock, atomics

- `Mutex<T>`, `RwLock<T>` + `Arc<T>` — shared state
- `Arc<Mutex<T>>` — стандартный паттерн для shared mutable state между потоками (≈ `lock` + shared object в C#)
- Poisoned mutex — что это и как обрабатывать
- `parking_lot` — популярная альтернатива `std::sync::Mutex`/`RwLock`: не poisoning, меньше размер, лучше производительность
- `std::sync::atomic` — атомарные типы (`AtomicBool`, `AtomicUsize`, `Ordering`)
- `OnceLock`, `LazyLock` — lazy initialization в многопоточном контексте (≈ `Lazy<T>` в C#)

### День 49: Каналы, Rayon

- `Condvar` — conditional variable для ожидания условий (≈ `Monitor.Wait/Pulse`)
- `Barrier` — точка синхронизации для группы потоков
- Channels: `std::sync::mpsc` (≈ `Channel<T>` в C#)
- `crossbeam` — продвинутые примитивы: MPMC channels, `SegQueue`, `ArrayQueue`, lock-free структуры
- `std::sync::mpsc` vs `crossbeam::channel` vs `tokio::sync::mpsc` — три разных channel API
- Паттерн "shared nothing" — передача данных через каналы вместо shared state
- `Rayon` — параллелизм данных без боли (≈ `Parallel.ForEach`). `.par_iter()`, `.par_bridge()`
- Thread-local storage: `thread_local!` macro

**Практика (на выбор):** (актуально после Дней 47-49)
- **Многопоточный файловый поиск** (аналог ripgrep в миниатюре) — spawn, Arc+Mutex, channels для результатов. Попробовать `std::thread::scope` как альтернативу. Использовать `walkdir` для обхода директорий.
- **Producer-consumer** — несколько producer-потоков генерируют данные, consumer-потоки обрабатывают через каналы.
- *Бонус:* реализовать одну задачу через `Arc<Mutex<T>>` и через channels — сравнить.
- *Промежуточное упражнение:* параллельная сортировка через `Rayon` с бенчмарком через `criterion`.

## Фаза 15 — Async/Await ★
≈ C# async, но runtime не встроен, и модель сложнее.

### День 50: async/await, Future, tokio основы

- `async fn`, `.await`, `Future` trait (≈ `Task<T>`)
- Lazy futures — в отличие от C# Task, Rust Future ничего не делает пока не awaited
- Почему нужен внешний runtime (`tokio`, `async-std`)
- `tokio` — de facto стандарт: spawn, select, timeout, channels
- `#[tokio::main]` и `#[tokio::test]` — макросы для входной точки async и тестов

### День 51: tokio экосистема

- `tokio::spawn` vs `tokio::task::spawn_blocking` — async задачи vs CPU-bound работа
- `tokio::sync` — `Mutex`, `Semaphore`, `Notify`, `broadcast`, `oneshot`
- `tokio::fs`, `tokio::io` — async файловые операции и I/O
- `tokio::time` — `sleep`, `interval`, `timeout`
- `async` closures и `Stream` trait (≈ `IAsyncEnumerable<T>`)
- `tokio-stream` / `futures::stream` — адаптеры для `Stream`

> Async vs threads — когда что: async для I/O-bound задач (сеть, файлы), threads для CPU-bound задач. В Rust граница явная: `tokio::spawn` для async, `std::thread::spawn` / `tokio::spawn_blocking` для CPU-bound.

### День 52: async pitfalls, async traits, cancellation

- Подводные камни: `Send` bounds, lifetime в async, `async` в trait'ах
- Нативные async trait'ы (стабильно с Rust 1.75): `async fn` в trait'ах напрямую; `async-trait` крейт для `dyn Trait` с async
- Cancellation: drop future = отмена. Отмена через `tokio::select!`, `AbortHandle`, или `tokio_util::CancellationToken`
- Backpressure в async: bounded channels, `Semaphore` для ограничения concurrency

### День 53: Structured concurrency, tower, graceful shutdown

- `Pin<T>` в контексте async — почему Future должен быть pinned для poll
- Structured concurrency: `JoinSet`, `tokio::select!`
- `futures` крейт: `join!`, `try_join!`, `select!`, `FuturesUnordered`
- `tower` — middleware layer для async сервисов (обзорно): `Service` trait, `Layer`
- Graceful shutdown паттерн: `tokio::signal::ctrl_c()` + `tokio::select!` + shutdown channel

**Практика:** (актуально после Дней 50-53) HTTP-клиент на `reqwest` + `tokio` — параллельные запросы к API через `JoinSet`, обработка ошибок, таймауты. Использовать `spawn_blocking` для CPU-bound обработки. Реализовать graceful shutdown.
- *Промежуточное упражнение:* простой async таймер — несколько задач с `tokio::time::sleep`, `tokio::select!` для выбора первой завершившейся.

## Фаза 16 — Unsafe и FFI *(опционально)*
Escape hatch из системы безопасности Rust. Нужен редко, но важно понимать. Можно пропустить и вернуться при необходимости.

### День 54: Unsafe и FFI

- `unsafe` блоки: 5 вещей, которые они разрешают
- Raw pointers (`*const T`, `*mut T`)
- `unsafe impl` для trait'ов
- FFI: `extern "C"`, `#[no_mangle]`, линковка C-библиотек
- `bindgen` — автогенерация Rust-обвязок из C-заголовков (обзорно)
- `cxx` — безопасный FFI для C++ (обзорно, если актуально)
- Когда unsafe оправдан, а когда нет
- Инварианты безопасности (safety contracts)
- `#![no_std]` — обзор embedded/bare-metal Rust

**Практика:** (актуально после Дня 54) Обёртка над простой C-библиотекой (например, `libc` функции).

## Фаза 17 — Макросы и метапрограммирование *(опционально)*
Кодогенерация на этапе компиляции. Мощнее чем C# source generators, но сложнее. Proc macros нужны редко — `macro_rules!` покрывает 90% случаев.

### День 55: Declarative macros (macro_rules!)

- Declarative macros (`macro_rules!`) — pattern matching на синтаксисе
- Фрагменты: `$x:expr`, `$x:ty`, `$x:ident`, `$x:tt` и др. — типы pattern-ов в макросах
- Повторения: `$($x:expr),*` — обработка переменного числа аргументов
- `compile_error!` — ошибка на этапе компиляции
- Когда `macro_rules!` достаточно

### День 56: Procedural macros

- Procedural macros: derive, attribute, function-like
- `syn` + `quote` — парсинг и генерация AST
- Когда макросы оправданы, а когда generic'и лучше
- Отладка макросов: `cargo-expand` для раскрытия, `eprintln!` в proc macros, `trace_macros!` (nightly)

**Практика:** (актуально после Дней 55-56) Derive-макрос для автогенерации `Builder` паттерна.

## Фаза 18 — Идиоматичные паттерны
Писать как Rustacean, а не как C#-разработчик на Rust.

### День 57: Паттерны: builder, typestate, RAII, API design

- Builder pattern (особенно для конфигураций, с `Option<T>` полями)
- Typestate pattern (состояние в системе типов — compile-time state machine)
- Extension trait pattern (добавление методов к чужим типам через trait)
- RAII (≈ `IDisposable`, но через `Drop` — автоматически)
- Prefer `&str` over `String` в аргументах, `impl Into<String>` для гибкости
- API дизайн: `AsRef<str>`, `Into<String>`, `impl AsRef<Path>` — гибкие аргументы функций

### День 58: Паттерны: parse don't validate, sealed traits, state machines

- Prefer iterators over indexing
- "Parse, don't validate" — вместо проверки данных на каждом шаге, парсить невалидные данные в валидный тип один раз
- Sealed trait pattern — ограничение реализации trait'а
- Enum-based polymorphism vs `dyn Trait` — когда что выбрать
- `enum` с именованными полями (struct variants)
- Мутация коллекций: `.drain()`, `.retain()`, `.split_off()` — модификация на месте без лишних аллокаций
- Infallible conversion pattern: `impl From<X> for Y` + использование `.into()`
- Error context pattern: `.map_err(|e| ...)` и `anyhow::Context` trait (`.context("описание")`)
- State machine через enum: `enum State { Idle, Running(Data), Done(Result) }` — compile-time гарантия валидных переходов

### День 59: Производительность и инструменты

**Производительность и инструменты:**
- Профилирование: `cargo flamegraph`, `perf` (Linux) / `Instruments` (macOS) / `ETW` (Windows)
- `cargo-expand` — развёртывание макросов для понимания кодогенерации
- `cargo-deny` / `cargo-audit` — аудит безопасности зависимостей, проверка лицензий
- `cargo-outdated` — проверка обновлений зависимостей
- Оптимизация аллокаций: `.with_capacity()`, `SmallVec`, переиспользование буферов
- LTO (Link-Time Optimization): `[profile.release] lto = true`
- `cargo-bloat` — анализ размера бинарника

**Практика:** (актуально после Дней 57-59) Применить паттерны к одному из предыдущих проектов: typestate, builder, "parse don't validate". Профилировать через `cargo flamegraph`.

## Фаза 19 — Финальный проект и экосистема
Собрать всё вместе в полноценном проекте.

### День 60: Обзор экосистемы и распространение

**Обзор экосистемы (что использовать для чего):**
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

**Распространение:**
- `cargo install` — установка бинарников
- `cargo publish` — публикация на crates.io
- Cross-compilation — компиляция под другие платформы
- `cross` — утилита для упрощённой кросс-компиляции через Docker

### День 61: Финальный проект

**Финальный проект:** CLI-приложение, объединяющее всё:
- Парсинг аргументов (`clap`)
- HTTP-запросы (`reqwest`) — async через `tokio`
- Сериализация (`serde_json` + `toml`)
- Обработка ошибок (`anyhow`/`thiserror`)
- Тесты (unit + integration), модули, документация
- Логирование (`tracing`)

> Идеи для финального проекта:
> - **CLI-клиент для публичного API** (GitHub, weather, и т.п.) — запрос данных, кэширование в файл, фильтрация и красивый вывод
> - **Агрегатор RSS/Atom лент** — async загрузка, парсинг XML, хранение в SQLite через `rusqlite`, CLI-интерфейс
> - **Утилита мониторинга** — периодические HTTP health-checks, уведомления, логирование, graceful shutdown

---

## Частые ошибки C#-разработчика в Rust

Типичные ловушки при переходе с C# на Rust — полезно перечитать после каждой фазы:

1. **Пытаться строить иерархии наследования** — в Rust нет наследования. Использовать enum + trait + composition
2. **Бороться с borrow checker** — если компилятор не даёт, скорее всего нужно переосмыслить дизайн (clone как временное решение)
3. **Злоупотреблять `.clone()`** — часто можно избежить через ссылки или `Cow`
4. **Использовать `Rc`/`RefCell` везде** — попытка воссоздать GC-семантику. Обычно есть более идиоматичное решение
5. **Возвращать `&str` из функций** — часто нужен `String` (owned), не ссылка на локальные данные
6. **Ожидать null** — в Rust нет null, используй `Option<T>`
7. **Ожидать exceptions** — ошибки возвращаются через `Result`, а не throw/catch
8. **Индексировать коллекции вместо итераторов** — `for i in 0..vec.len()` -> `for item in &vec`
9. **Забывать про `move` в closures** — особенно при передаче closures в другой поток или async
10. **Пытаться мутировать через shared reference** — `&T` не даёт мутировать, нужен `&mut T` или interior mutability
11. **Блокирующий код в async контексте** — вызов `std::thread::sleep` или `Mutex::lock` из std внутри async функции блокирует весь runtime. Использовать `tokio::time::sleep` и `tokio::sync::Mutex`
12. **Ожидать неявные числовые конверсии** — `i32 + usize` не компилируется, нужен явный `as` или `try_into()`
13. **Сравнивать `String` и `&str` напрямую** — `==` работает благодаря `Deref`, но передать `String` куда ожидается `&str` без `&` не получится
14. **Использовать `unwrap()` повсюду** — в продакшене — `expect()` с контекстом, `?` для propagation, или комбинаторы
15. **Путать `iter()`, `into_iter()`, `iter_mut()`** — `for item in vec` делает `into_iter()` (потребляет), `for item in &vec` — `iter()` (заимствует)
16. **Создавать God-struct с `Arc<Mutex<...>>` на каждое поле** — лучше передавать данные через каналы
17. **Возвращать ссылку на локальную переменную** — в Rust ссылка на локальные данные не переживёт функцию. Решение: возвращать owned тип
18. **Забывать `.await`** — `async fn` возвращает `Future`, который ничего не делает без `.await` (lazy futures)
19. **Держать `MutexGuard` через `.await`** — guard не `Send`, решение: ограничить scope guard'а блоком `{ }` перед `.await`
20. **Писать `impl` методы, возвращающие `Self`, и ожидать полиморфизм** — `Self` в Rust это конкретный тип, не динамический

---

## Полезные команды cargo (справочник)

```bash
cargo new project_name          # создать новый проект
cargo init                      # инициализировать в текущей директории
cargo build                     # собрать (debug)
cargo build --release           # собрать (release, с оптимизациями)
cargo run                       # собрать и запустить
cargo run -- args               # запустить с аргументами
cargo check                     # проверить без компиляции (быстрее build)
cargo test                      # запустить тесты
cargo test test_name            # запустить конкретный тест
cargo test -- --nocapture       # показать stdout в тестах
cargo clippy                    # линтинг
cargo fmt                       # форматирование кода
cargo doc --open                # сгенерировать и открыть документацию
cargo add crate_name            # добавить зависимость
cargo remove crate_name         # удалить зависимость
cargo update                    # обновить зависимости (в рамках SemVer)
cargo tree                      # дерево зависимостей
cargo bench                     # запустить бенчмарки
cargo clean                     # очистить target/
RUST_BACKTRACE=1 cargo run      # с backtrace при панике
```

---

## Дополнительные коллекции (справочно)

За пределами `Vec`, `HashMap`, `HashSet` — когда нужны:
- `BTreeMap<K,V>` / `BTreeSet<T>` — отсортированные, `K: Ord` (≈ `SortedDictionary`)
- `VecDeque<T>` — двусторонняя очередь (≈ `LinkedList<T>` для FIFO/LIFO)
- `LinkedList<T>` — почти никогда не нужен (медленнее `VecDeque` из-за кеша)
- `BinaryHeap<T>` — приоритетная очередь (≈ `PriorityQueue`)
- `IndexMap<K,V>` / `IndexSet<T>` (крейт `indexmap`) — сохраняют порядок вставки (≈ C# `Dictionary`, который de facto сохраняет порядок)

---

## Рекомендуемые ресурсы

**Основные:**
1. **The Rust Book** — `doc.rust-lang.org/book` (фазы 1-12)
2. **Rustlings** — интерактивные упражнения, идеально для фаз 1-6
3. **Rust by Example** — примеры вместо теории
4. **Exercism Rust track** — задачи с ревью от сообщества
5. **100 Exercises To Learn Rust** — `rust-exercises.com` (структурированные упражнения)
6. **Comprehensive Rust** — `google.github.io/comprehensive-rust` (ускоренный курс от Google, идеально для опытных разработчиков)

**Продвинутые:**
7. **"Programming Rust" (O'Reilly)** — глубокое понимание всех тем
8. **The Rustonomicon** — `doc.rust-lang.org/nomicon` (unsafe, layout, UB)
9. **Asynchronous Programming in Rust** — `rust-lang.github.io/async-book`
10. **Rust Design Patterns** — `rust-unofficial.github.io/patterns`
11. **Rust Atomics and Locks** (Mara Bos) — concurrency в деталях
12. **Rust for Rustaceans** (Jon Gjengset) — продвинутые темы для тех, кто освоил основы

**Видео:**
13. **Jon Gjengset (YouTube)** — `youtube.com/@jonhoo` — глубокие стримы по Rust (Crust of Rust серия — разбор конкретных тем: lifetimes, smart pointers, async и т.д.)
14. **Let's Get Rusty (YouTube)** — `youtube.com/@letsgetrusty` — разбор The Rust Book по главам, хорош для начинающих
15. **No Boilerplate (YouTube)** — `youtube.com/@NoBoilerplate` — короткие мотивационные видео о философии Rust

**Шпаргалки:**
16. **Rust Cheat Sheet** — `cheats.rs` (всё на одной странице)
17. **Rust API Guidelines** — `rust-lang.github.io/api-guidelines`
18. **Blessed.rs** — `blessed.rs` (рекомендованные крейты по категориям)
