# The Sims 3 — Android ARM64 Port (Updates)

Официальный канал облачных обновлений APK для порта **The Sims 3 ARM64 на Android**.

- Telegram-канал проекта: https://t.me/Sims_android
- Связь с разработчиком: https://t.me/Repin0

## Актуальная версия: `v0.1.7` (код `17`)

- **APK (обновление поверх установленной игры, OBB и сохранения не затираются):** [Скачать s3port-0.1.7-arm64.apk (57.07 МБ)](https://github.com/SapnaRu/sims3-android-updates/releases/download/v0.1.7/s3port-0.1.7-arm64.apk)
- **Страница релиза:** https://github.com/SapnaRu/sims3-android-updates/releases/tag/v0.1.7
- **SHA-256:** `3a36693086eea4831a652a1449db1e4961c3c3b863fd4f3884f39bb3a50d67f6`

### Что нового

- Встроенный загрузчик файлов игры прямо внутри лаунчера (без XAPK и сторонних установщиков!)
- Фоновая загрузка (Foreground Service) чанками по 128 МБ с паузой, докачкой по HTTP Range, проверкой SHA-256 и экономией памяти (6,5 ГБ вместо 13 ГБ)
- Поддержка облачного конфига серверов content.json с зеркалами
- Исправлена автоподстановка пробелов клавиатурой в полях URL

---

*Этот репозиторий используется встроенным автообновлением лаунчера (`latest.json` + GitHub Releases).*
