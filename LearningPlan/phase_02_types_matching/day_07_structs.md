# День 7: Structs, impl, associated functions

- Tuple structs: `struct Meters(f64)` — newtype pattern (zero-cost обёртка для type safety)
- `struct`, `enum`, `impl` — методы для обоих (в C# нет `impl` для enum). Методы на `enum` — мощная замена иерархиям классов
- Associated functions vs methods: `fn new() -> Self` vs `fn method(&self)` (≈ конструктор vs метод экземпляра)
- Несколько `impl` блоков для одного типа (≈ `partial class`)
