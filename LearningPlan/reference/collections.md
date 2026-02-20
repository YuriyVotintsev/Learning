# Дополнительные коллекции

За пределами `Vec`, `HashMap`, `HashSet` — когда нужны:

- `BTreeMap<K,V>` / `BTreeSet<T>` — отсортированные, `K: Ord` (≈ `SortedDictionary`)
- `VecDeque<T>` — двусторонняя очередь (≈ `LinkedList<T>` для FIFO/LIFO)
- `LinkedList<T>` — почти никогда не нужен (медленнее `VecDeque` из-за кеша)
- `BinaryHeap<T>` — приоритетная очередь (≈ `PriorityQueue`)
- `IndexMap<K,V>` / `IndexSet<T>` (крейт `indexmap`) — сохраняют порядок вставки (≈ C# `Dictionary`, который de facto сохраняет порядок)
