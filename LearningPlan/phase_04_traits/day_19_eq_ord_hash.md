# День 19: PartialEq/Eq, PartialOrd/Ord, Hash, Display

- `PartialEq`/`Eq` и `PartialOrd`/`Ord` — зачем два уровня: `f64` реализует `PartialEq`, но не `Eq` (NaN != NaN)
- `Hash` trait — необходим для ключей `HashMap`/`HashSet`; `#[derive(Hash)]`
- Реализация `Display` для своих типов (≈ `ToString()` в C#)
- Прочие `std::fmt` traits: `Binary`, `LowerHex`, `UpperHex`, `Octal`
