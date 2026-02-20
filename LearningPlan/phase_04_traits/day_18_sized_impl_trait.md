# День 18: Sized, impl Trait, derive macros

- `Sized` trait — по умолчанию все generics `T: Sized`; `?Sized` снимает ограничение
- `impl Trait` в аргументах и возвратах
- `-> impl Trait` vs `-> Box<dyn Trait>` — static vs dynamic dispatch при возврате из функций
- Derive macros (`#[derive(Debug, Clone, PartialEq)]`)
