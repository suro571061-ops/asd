ДОМОВИК — СБОРКА APK

СПОСОБ 1. БЕЗ УСТАНОВКИ ПРОГРАММ (через GitHub, бесплатно)
1. Зарегистрируйтесь на github.com и нажмите "New repository" (назовите, например, domovik).
2. Нажмите "uploading an existing file" и перетащите ВСЕ файлы и папки из этого архива
   (включая скрытую папку .github). Нажмите "Commit changes".
3. Откройте вкладку "Actions". Сборка запустится сама (если нет: Build APK -> Run workflow).
4. Через 3-5 минут откройте завершённую сборку, внизу в разделе Artifacts скачайте "domovik-apk".
5. Внутри архива файл app-debug.apk. Отправьте его себе в Telegram, откройте на телефоне
   и разрешите установку из неизвестных источников.

СПОСОБ 2. НА КОМПЬЮТЕРЕ
Нужны Node.js 20+ и Android Studio.
1. В папке проекта выполните:  npm install
2. Затем:  npx cap add android
3. Затем:  npx cap sync android
4. Затем:  npx cap open android
5. В Android Studio: Build -> Build Bundle(s) / APK(s) -> Build APK(s).

ИЗМЕНЕНИЕ ПРИЛОЖЕНИЯ
Все приложение лежит в файле www/index.html.
После правок снова выполните сборку.
