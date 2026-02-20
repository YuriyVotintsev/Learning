# День 8: Enums с данными, обзор Option

- `enum` с данными (≈ discriminated unions): кортежные варианты `Variant(T)`, struct-варианты `Variant { field: T }`, unit-варианты `Variant`
- `Option<T>` — обзорно: возвращается из `HashMap::get`, `Vec::first`, `Iterator::next`. Подробно в Фазе 6

> `Option` и `Result` — это обычные enum-ы Rust, а не магия языка. `enum Option<T> { Some(T), None }` и `enum Result<T, E> { Ok(T), Err(E) }`. Оператор `?` — синтаксический сахар. Nullable types и exceptions заменены обычными типами данных.

> `impl Trait` нельзя использовать в `let`-привязках: `let x: impl Foo = ...` не работает. Тип переменной всегда конкретный, выводится компилятором. `impl Trait` — только в аргументах и возвратах функций.
