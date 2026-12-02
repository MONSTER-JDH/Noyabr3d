НОЯБРЬ 2026 — сборка APK (Android Studio)

Что нужно: компьютер и бесплатная программа Android Studio (https://developer.android.com/studio).

1. Распакуй архив. Получится папка Noyabr2026.
2. Запусти Android Studio, выбери Open и укажи папку Noyabr2026 (ту, где лежит файл settings.gradle).
3. Подожди, пока идёт Sync (внизу полоса загрузки). Если Android Studio предложит скачать
   Android SDK Platform 34 или обновить Gradle, соглашайся.
4. Меню Build → Build Bundle(s) / APK(s) → Build APK(s).
5. Когда появится окно «APK(s) generated successfully», нажми locate.
   Файл называется app-debug.apk (папка app/build/outputs/apk/debug).
6. Скинь app-debug.apk на телефон и открой его. Андроид попросит разрешить установку
   из неизвестных источников, разреши.

Игра лежит внутри приложения: app/src/main/assets/index.html (вместе с музыкой). Интернет не нужен.
Экран закреплён вертикально (поменять можно в AndroidManifest.xml, строка screenOrientation).
Если захочешь обновить игру, просто замени файл index.html в этой папке на новый и собери APK заново.
