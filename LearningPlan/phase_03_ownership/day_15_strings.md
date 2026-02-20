# День 15: Строки: String vs &str, UTF-8, конверсии

- `String` vs `&str` — кто чем владеет, когда что использовать
- UTF-8 по умолчанию — `.chars()` vs `.bytes()` vs `.grapheme_clusters()` (unicode-segmentation)
- Невозможность индексации строк: `s[0]` не работает — и почему это правильно
- Преобразования: `.to_string()`, `.to_owned()`, `String::from()`, `.as_str()`
