# MinePreAlfa — сборка Android APK через GitHub

## Что внутри
- `www/index.html` — исходная HTML-игра из предоставленного файла.
- `capacitor.config.ts` — настройки Android-оболочки.
- `.github/workflows/android-apk.yml` — автоматическая сборка APK через GitHub Actions.

## Как получить APK
1. Создайте новый пустой репозиторий на https://github.com.
2. Распакуйте этот архив и загрузите **содержимое** папки в корень репозитория (не саму папку).
3. В GitHub откройте вкладку **Actions** и разрешите запуск Actions, если GitHub попросит.
4. Запустите workflow **Build Android APK** кнопкой **Run workflow**. Также сборка запускается при push в ветку `main`.
5. Откройте завершённый запуск workflow, прокрутите до **Artifacts** и скачайте `MinePreAlfa-debug-apk`.
6. Распакуйте скачанный artifact — внутри будет `app-debug.apk`. Перенесите APK на Android и установите. Для установки может потребоваться разрешить установку приложений из этого источника.

## Важно
- Это debug APK для тестирования и личной установки, не подписанный релиз для Google Play.
- Игра загружает Three.js из CDN (cdnjs/jsDelivr/unpkg), поэтому при первом запуске и для работы 3D-движка нужен интернет.
- GitHub Actions автоматически выставляет `android:screenOrientation="landscape"` для MainActivity, чтобы приложение запускалось в горизонтальном режиме.
- При изменении игры замените `www/index.html` и отправьте commit в `main`, после чего GitHub соберёт новый APK.
