# День 27: Паника и восстановление

- `panic!` vs recoverable errors — когда что
- Когда `unwrap()`/`expect()` допустимо (тесты, прототипы, инварианты)
- `expect()` предпочтительнее `unwrap()` — при панике сообщение показывает контекст
- `std::panic::catch_unwind` — перехват паник (обзорно; используется в FFI boundaries и thread pools)
