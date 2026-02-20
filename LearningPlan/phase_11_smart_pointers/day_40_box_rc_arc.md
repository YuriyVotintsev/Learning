# День 40: Box, Rc, Weak, Arc

- `Box<T>` — аллокация на куче, рекурсивные типы
- `Box<str>` и `Box<[T]>` — экономия памяти по сравнению с `String` и `Vec<T>` (на одно поле `capacity` меньше)
- `Rc<T>` — reference counting (≈ shared_ptr, нет в C# т.к. GC)
- `Weak<T>` — слабые ссылки для разрыва циклов в `Rc`
- `Arc<T>` — atomic Rc для многопоточности
- `Rc<RefCell<T>>` — стандартная комбинация для shared mutable state в однопоточном коде (≈ обычная ссылка на объект в C#)

> Рекурсия в Rust: нет гарантии TCO (tail call optimization), стек ограничен (~8 MB). Для глубоких рекурсий использовать итерацию или `Box`.
