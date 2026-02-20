# День 44: HashMap entry, Pin, PhantomData, layout

- `HashMap::entry()` API — `or_insert`, `or_insert_with`, `and_modify`. `BTreeMap` имеет идентичный entry API
- `HashMap` и Hasher: по умолчанию `SipHash` (защита от HashDoS), для performance `ahash`/`FxHashMap`
- `Pin<T>` — зачем нужен: самоссылающиеся структуры, основа для `Future`. Концептуальное понимание
- `PhantomData<T>` — маркерный тип для lifetimes и generics без хранения данных (обзорно)
- `enum` size/layout и niche optimization: `Option<Box<T>>` имеет тот же размер, что и `Box<T>`
- `#[repr(C)]`, `#[repr(u8)]`, `#[repr(transparent)]` — контроль layout'а

---

## Практика (после Дней 42-44)

Расширить дерево из Фазы 11 — использовать `Entry` API для построения индекса узлов. Реализовать trait object для обхода дерева разными стратегиями (enum dispatch vs `dyn Trait`).
