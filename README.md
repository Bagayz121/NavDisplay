# lab11 — Navigation 3 & NavDisplay

Лабораторная работа №11 «Navigation 3 and NavDisplay»: навигация между тремя
экранами в одном Activity с помощью `NavDisplay`, сериализуемых ключей
навигации и стека возврата.

## Экраны и сценарий

1. **Home** (`HomeScreen`) — поле ввода имени и кнопка **Register**.
2. **Welcome** (`WelcomeScreen(name)`) — приветствие с переданным именем и
   кнопка **Set up your Profile**.
3. **Profile** (`ProfileScreen`) — кнопка **Go Home**, очищающая стек до
   главного экрана.

Ключи навигации объявлены в `NavKeys.kt` как `@Serializable` объекты/класс,
реализующие `NavKey`. В `MainActivity.kt` функция `MainScreen` создаёт стек
через `rememberNavBackStack(HomeScreen)` и передаёт его в `NavDisplay` вместе
с `entryProvider`, где зарегистрированы все три пункта назначения.

Кнопка **Go Home** и системная кнопка «Назад» очищают стек до `HomeScreen`
(цикл `while (backStack.size > 1) removeLastOrNull()`), поэтому с экрана
профиля приложение сразу возвращается на главный экран.

## Структура

```
app/src/main/java/com/example/lab11/
├── MainActivity.kt          # MainScreen, NavDisplay, back stack
├── NavKeys.kt               # HomeScreen, WelcomeScreen(name), ProfileScreen
└── screens/
    ├── Home.kt              # ввод имени + Register
    ├── Welcome.kt           # приветствие + Set up your Profile
    └── Profile.kt           # Go Home
```

## Зависимости

В `gradle/libs.versions.toml` добавлены:

- `androidx.navigation3:navigation3-runtime:1.0.0`
- `androidx.navigation3:navigation3-ui:1.0.0`
- `kotlinx-serialization-core:1.9.0`
- `kotlinx-serialization-json:1.9.0`
- плагин `org.jetbrains.kotlin.plugin.serialization` версии `2.2.10`
  (в проекте используется Kotlin `2.2.10`).

`compileSdk` в проекте уже равен 37, что выше требуемого в лабораторной 36.

Версия Navigation 3 обновлена с `1.0.0-alpha05` до стабильной `1.0.0`:
`alpha05` была собрана против `navigationevent-compose:1.0.0-alpha04` и на
устройстве падала с `NoSuchMethodError` в `NavigationEventHandlerKt`, так как
`navigationevent-compose` разрешалась в версию `1.0.0`.

## Как проверить

1. Собрать и запустить приложение:

   ```bash
   ./gradlew assembleDebug
   ```

2. На главном экране ввести имя и нажать **Register** — откроется экран
   приветствия с введённым именем.
3. Нажать **Set up your Profile** — откроется экран профиля.
4. Нажать **Go Home** — стек очищается, открывается главный экран.
5. Повторить переходы и нажать системную кнопку «Назад» на экране профиля —
   приложение также вернётся сразу на главный экран.
