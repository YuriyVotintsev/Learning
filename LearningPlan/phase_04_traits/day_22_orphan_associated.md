# День 22: Orphan rule, associated types, trait objects, Fn traits

- Orphan rule: нельзя реализовать чужой trait для чужого типа — обход через Newtype
- Associated types в trait'ах (обзорно) — `Iterator` как пример: `type Item`
- Trait objects (`dyn Trait`) — динамический dispatch, когда нужен (подробнее в Фазе 12)
- `Fn`/`FnMut`/`FnOnce` — три closure trait'а; полная картина с closures — в Фазе 8

---

## Практика (после Дней 17-22)

Библиотека валидации (validate email, URL, и т.п.) — свои trait'ы, generics, конверсии через `From`/`TryFrom`. Бонус: trait с associated type (например, `type Error`).

- *Подсказка:* реализовать trait для чужого типа (например, `Display` для `Vec<T>`) — столкнуться с orphan rule. Решить через newtype wrapper.
