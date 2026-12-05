# MEMORIA

- 2026-12-05: Создан локальный git-репозиторий и заготовка (README, .gitignore). Цель пользователя — улучшить Android-порт PunchTheWalls; исходники порта пока не добавлены.
- 2026-12-05: Скачан PunchTheWalls.apk (215M) из релиза 0.1 (OnePlus5Elite/PunchTheWalls_CO-OP) в корень проекта; APK не коммитится (.gitignore).
- 2026-12-05: Собран PunchTheWalls_mod.apk (подписан). Правки: lib/arm64-v8a/libapkaward.so — JNI_OnLoad запатчен (возврат JNI_VERSION_1_6) для отключения заставки APKAWARD; Unity Texture2D `logo` сделан прозрачным; кнопки sprint/jump/punch/charge/crouch/interact/map/pause/joystick/tab_charged перекрашены (кирпичный #784834, ~50% альфа, светлые иконки) через UnityPy. Рабочие файлы в work/ (не коммитить).
