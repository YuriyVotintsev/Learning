# День 38: Продвинутое тестирование

- `rstest` — параметризованные тесты и fixtures (≈ `[Theory]`/`[InlineData]` в xUnit)
- `cargo-nextest` — более быстрый test runner (де-факто стандарт в серьёзных проектах)
- `insta` — snapshot testing: записывает эталонный вывод в файл и сравнивает. `cargo insta review` для интерактивного принятия
- `proptest` / `quickcheck` — property-based testing (обзорно)
- `mockall` — мокирование trait'ов (обзорно)
