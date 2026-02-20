# День 9: Pattern matching

- Pattern matching (`match`, `if let`, `while let`, guards, destructuring, `_` wildcard)
- Or-patterns: `A | B => ...` — несколько паттернов в одной ветке
- Exhaustive `match` — компилятор требует покрыть ВСЕ варианты (в C# `switch` не обязывает)
- `match` на числовых диапазонах: `1..=5 => ...`
- Деструктуризация в `let`, `for`, аргументах функций: `let (x, y) = tuple;`, `for (i, val) in iter.enumerate()`
