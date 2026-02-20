# День 58: Паттерны: parse don't validate, sealed traits, state machines

- Prefer iterators over indexing
- "Parse, don't validate" — вместо проверки данных на каждом шаге, парсить невалидные данные в валидный тип один раз
- Sealed trait pattern — ограничение реализации trait'а
- Enum-based polymorphism vs `dyn Trait` — когда что выбрать
- `enum` с именованными полями (struct variants)
- Мутация коллекций: `.drain()`, `.retain()`, `.split_off()` — модификация на месте без лишних аллокаций
- Infallible conversion pattern: `impl From<X> for Y` + использование `.into()`
- Error context pattern: `.map_err(|e| ...)` и `anyhow::Context` trait (`.context("описание")`)
- State machine через enum: `enum State { Idle, Running(Data), Done(Result) }` — compile-time гарантия валидных переходов
