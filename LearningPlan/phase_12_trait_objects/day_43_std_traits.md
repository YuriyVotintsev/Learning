# День 43: Стандартные traits, deref coercion, newtype

- `Deref`/`DerefMut`, `Drop`, `From`/`Into`, `TryFrom`/`TryInto`, `AsRef`/`AsMut`
- `Borrow`/`ToOwned` — обобщение `&str`/`String`, `&[T]`/`Vec<T>` (важно для `Cow` и `HashMap::get`)
- `Deref` coercion — почему `&String` автоматически становится `&str`
- Newtype pattern (обёртка для type safety: `struct UserId(u64)`) — обход orphan rule, zero-cost
- Продвинутый pattern matching: `@` bindings, nested patterns
