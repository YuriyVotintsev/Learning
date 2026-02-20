# День 28: Свои типы ошибок, thiserror/anyhow

- Custom error enum с вариантами для каждого типа ошибки
- Error conversion через `From` trait
- `Box<dyn Error>` vs конкретные типы — `Box<dyn Error>` стирает конкретный тип ошибки (≈ `catch (Exception)`)
- `thiserror` — derive для error types (для библиотек)
- `anyhow` — erasure для error types (для приложений)
- `thiserror` vs `anyhow` — когда что: `thiserror` для библиотек, `anyhow` для бинарников
- `miette` — альтернатива для CLI с красивым диагностическим выводом ошибок

---

## Практика (после Дней 25-28)

Переработать парсер из Фазы 3 — заменить `.unwrap()` на полноценную обработку ошибок. Свои типы ошибок через `thiserror`, `?` повсюду.
