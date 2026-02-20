# День 26: Result\<T, E>

- `Result<T, E>` — замена try/catch. `Ok(x)` / `Err(e)`
- Комбинаторы `Result`: `.map()`, `.and_then()`, `.unwrap_or_else()`, `.map_err()`, `.or_else()`, `.ok()`, `.inspect()`, `.inspect_err()`
- Оператор `?` для propagation (≈ `?.` но для ошибок)
- `?` в `main()`: `fn main() -> Result<(), Box<dyn Error>>`
