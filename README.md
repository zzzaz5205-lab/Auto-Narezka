# Нарезчик — мобильное приложение (Capacitor → APK)

## Собрать APK без установки Android Studio
1. Создай репозиторий на GitHub, залей туда содержимое этой папки.
2. Вкладка Actions → "Build APK" → Run workflow (запускается и сам при push).
3. Через пару минут скачай артефакт `narezchik-apk` → внутри app-debug.apk → установи на телефон.

## Локально
npm install && npx cap add android && npx cap sync android && npx cap open android
(Build → Build APK)

Весь UI лежит в www/index.html. Данные хранятся в localStorage на телефоне.
