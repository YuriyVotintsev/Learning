# День 25: Option\<T>

- `Option<T>` — замена null. `Some(x)` / `None`
- Комбинаторы `Option`: `.map()`, `.and_then()`, `.unwrap_or()`, `.unwrap_or_default()`, `.filter()`, `.zip()`, `.flatten()`, `.as_ref()`, `.as_deref()`
- `Option` и pattern matching — `if let Some(x)`, `while let`
- `let-else`: `let Some(x) = val else { return; };` — ранний выход без вложенности
