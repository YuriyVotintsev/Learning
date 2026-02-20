# День 23: Lifetimes: концепция и elision rules

- Lifetimes (`'a`) — сначала elision rules (неявные), потом явные
- Lifetime elision rules: 3 правила компилятора для автоматического вывода lifetimes (знать, когда можно опустить `'a`)
- Lifetime elision в `impl` блоках — отдельный набор правил
- Когда lifetime нужен явно: структуры с ссылками, несколько ссылочных параметров
