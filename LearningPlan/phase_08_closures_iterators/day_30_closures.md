# День 30: Closures и ownership

- Closures: `Fn`, `FnMut`, `FnOnce` — три trait'а, привязка к ownership
- `move` keyword в closures — принудительный захват по значению
- Когда closure делает move, когда borrow
- Возврат closures из функций: `-> impl Fn(...)` для одного типа, `-> Box<dyn Fn(...)>` для динамического

> Комбинаторы `Option`/`Result` из Фазы 6 (`.map()`, `.and_then()`) — это closures в действии.
