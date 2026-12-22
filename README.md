# OpenSource Chaos & Delete Cube (Horizon 0.2 Mod)

Готовый проект мода для **Horizon** (Minecraft 26.3+ на Rust) и мобильного порта **Starling (Android)**, полностью совместимый с актуальным API `0.2`.

## Как собрать `.hmod` на GitHub (без ПК)
1. Загрузите содержимое этого архива в корень нового репозитория на GitHub (чтобы `Cargo.toml`, `horizon-mod.toml` и папка `.github/` лежали в корне).
2. Откройте вкладку **Actions** — воркфлоу `Build Horizon Mod (.hmod)` автоматически скачает SDK Horizon, скомпилирует мод и проверит его через `cargo horizon-mod check`.
3. Скачайте готовый `opensource_chaos.hmod` из раздела **Artifacts** внизу завершенной сборки.

## Установка в Horizon / Starling
1. Поместите `opensource_chaos.hmod` в папку `horizon-mods/` вашего инстанса.
2. Добавьте в файл `horizon-mods.txt` строку:
   ```text
   mod.opensource_chaos:true
   ```
