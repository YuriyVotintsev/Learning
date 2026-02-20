# День 54: Unsafe и FFI

- `unsafe` блоки: 5 вещей, которые они разрешают
- Raw pointers (`*const T`, `*mut T`)
- `unsafe impl` для trait'ов
- FFI: `extern "C"`, `#[no_mangle]`, линковка C-библиотек
- `bindgen` — автогенерация Rust-обвязок из C-заголовков (обзорно)
- `cxx` — безопасный FFI для C++ (обзорно, если актуально)
- Когда unsafe оправдан, а когда нет
- Инварианты безопасности (safety contracts)
- `#![no_std]` — обзор embedded/bare-metal Rust

---

## Практика (после Дня 54)

Обёртка над простой C-библиотекой (например, `libc` функции).
