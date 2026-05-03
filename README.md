# Finance Tracker

Android-приложение для локального контроля личных финансов без прямого доступа к банковским API.

## Что реализовано

- Android/Kotlin приложение с MVVM и слоями `domain`, `data`, `scanner`, `presentation`.
- Notification Listener Service для чтения банковских уведомлений.
- Regex-шаблоны с named groups: `amount`, `currency`, `description`, `merchant`.
- Accessibility Service с throttling и OCR через ML Kit Text Recognition.
- Room + SQLCipher: локальная база шифруется passphrase, защищенной Android Keystore.
- Дедупликация транзакций через fingerprint.
- Автокатегоризация по системным ключевым словам и пользовательским исправлениям.
- Compose UI: дашборд, расходы по категориям, история, ручное добавление, категории, шаблоны, логи ошибок.
- Seed-шаблоны для нескольких банковских package id Казахстана: Kaspi, Halyk/Homebank, Forte.

## Сборка

Требования:

- Android Studio с Android SDK 35.
- JDK 17.
- JDK 17. Gradle Wrapper 8.9 уже включен в репозиторий.

Команды:

```bash
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
```

Если JDK не установлен локально, откройте папку проекта в Android Studio и запустите `Run app` после установки/выбора JDK 17.

## Запуск на устройстве

1. Установите debug APK на Android-устройство или эмулятор.
2. В приложении откройте `Уведомления` и включите `Finance notification reader`.
3. Откройте `Accessibility` и включите `Finance screen parser`.
4. В разделе `Шаблоны` проверьте package id банка и regex под формат уведомлений.

## Regex-шаблоны

Рекомендуемый формат:

```regex
(?s)(?<description>.*?)(?<amount>[+-]?\s?\d[\d\s.,]{1,18})\s?(?<currency>₸|тг|тенге|KZT|USD|\$|EUR|€|RUB|₽|руб)
```

Обязательная группа: `amount`.

Опциональные группы:

- `currency`
- `description`
- `merchant`

Если тип операции не задан шаблоном, приложение определяет его по словам вроде `покупка`, `оплата`, `поступление`, `credited`, `transfer`.

## Ограничения Android

- Пользователь должен включить Notification Listener и Accessibility вручную в системных настройках.
- `AccessibilityService.takeScreenshot()` доступен на Android 11+ и требует `android:canTakeScreenshot="true"`.
- Некоторые банковские приложения могут блокировать screenshots или скрывать содержимое защищенных окон.
- На новых версиях Android часть чувствительного текста уведомлений может редактироваться системой.
- OCR запускается не чаще одного раза в 30 секунд для одного package id, чтобы снизить расход батареи.

## Безопасность

- Данные не отправляются на сервер.
- Backup отключен для базы и shared preferences.
- SQLCipher passphrase создается случайно и хранится в зашифрованном виде через Android Keystore.
- Для будущей синхронизации стоит добавлять отдельный opt-in sync-модуль, а не включать передачу данных по умолчанию.

## Основные файлы

- `app/src/main/java/com/example/financetracker/scanner/notification/BankNotificationListenerService.kt`
- `app/src/main/java/com/example/financetracker/scanner/accessibility/BankAccessibilityService.kt`
- `app/src/main/java/com/example/financetracker/domain/parser/NotificationTemplateParser.kt`
- `app/src/main/java/com/example/financetracker/domain/parser/ScreenTextParser.kt`
- `app/src/main/java/com/example/financetracker/data/local/AppDatabase.kt`
- `app/src/main/java/com/example/financetracker/presentation/MainActivity.kt`

## Использованные официальные документы

- [NotificationListenerService](https://developer.android.com/reference/android/service/notification/NotificationListenerService)
- [AccessibilityService](https://developer.android.com/reference/android/accessibilityservice/AccessibilityService.html)
- [ML Kit Text Recognition for Android](https://developers.google.com/ml-kit/vision/text-recognition/v2/android)
- [Room local database](https://developer.android.com/room)
