# День 41: Interior mutability (Cell, RefCell, Cow)

- `RefCell<T>` — interior mutability, runtime borrow checking
- `Cell<T>` — interior mutability для `Copy` типов (без runtime borrow check)
- `Cow<'a, T>` — clone-on-write, оптимизация строк и не только
- `Cow<'a, str>` на практике — функция принимает и `&str`, и `String`, клонирует только при необходимости

## Interior mutability как паттерн

- Общая идея: мутировать данные через shared reference (`&T`)
- `Cell<T>` — для `Copy` типов, zero-cost
- `RefCell<T>` — для любых типов, runtime borrow checking, паника при нарушении
- `Mutex<T>` (Фаза 14) — потокобезопасный аналог `RefCell`
- `RwLock<T>` (Фаза 14) — потокобезопасный аналог с разделением read/write
- Когда interior mutability оправдана: кеши, счётчики, observer pattern

---

## Практика (после Дней 40-41)

Дерево (AST или DOM) на `Box`/`Rc`/`Weak`, обход через итераторы. Реализация `Display` для красивого вывода дерева.
