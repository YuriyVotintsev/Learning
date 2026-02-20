# День 12: Borrowing и правила заимствования

- Borrowing: `&T` (shared) и `&mut T` (exclusive)
- Правила заимствования: один `&mut` ИЛИ много `&`, но не оба
- NLL (Non-Lexical Lifetimes) — borrow живёт до последнего использования, а не до конца scope
