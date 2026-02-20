# День 42: Trait objects и dispatch

- Trait objects (`dyn Trait`) vs static dispatch (`impl Trait`) — trade-offs, vtable
- Object safety — какие trait'ы можно использовать как `dyn Trait`
- Enum dispatch vs `dyn Trait` — когда варианты известны заранее, `enum` быстрее (нет vtable). Правило: закрытый набор -> enum, расширяемый набор -> `dyn Trait`
- Associated types в trait'ах (≈ generic параметр, но фиксированный при реализации)
