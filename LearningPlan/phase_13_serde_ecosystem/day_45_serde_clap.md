# День 45: serde, форматы, clap, tracing

- `serde` — `Serialize`/`Deserialize` derive macros
- `serde_json`, `toml`, `serde_yaml` — форматы
- Атрибуты: `#[serde(rename)]`, `#[serde(default)]`, `#[serde(skip)]`, `#[serde(flatten)]`, `#[serde(tag)]`, `#[serde(untagged)]`
- Кастомная сериализация
- `clap` — парсинг аргументов CLI (≈ `System.CommandLine`)
- `tracing` / `log` — логирование (≈ `ILogger` / `Serilog`)
- `tracing` vs `log`: `log` — простой, `tracing` — structured logging + spans + async-aware
