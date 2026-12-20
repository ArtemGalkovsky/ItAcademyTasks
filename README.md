# Lesson 2 — UI-меню на uGUI и TextMesh Pro

Учебный проект: главное меню и пять экранов-разделов с кнопками, переключателями,
выпадающим списком, полем ввода и прокруткой. Навигация и сброс состояния реализованы
скриптами на `MonoBehaviour`.

## Стек

- Unity `6000.0.23f1`, URP `17.0.3`, uGUI `2.0.0`, TextMesh Pro, Input System `1.11.1`
- Платформа: Windows (отдельной сборки в ветке нет)

## Сцена

`Assets/Scenes/Menu.unity` — единственная сцена и стартовая сцена в Build Settings.

### Иерархия

- `MainMenuCanvas` — главное меню: кнопки `Buttons`, `Toggles`, `Dropdown`, `Input`, `ScrollView`.
- `ButtonsCanvas` — раздел `Buttons`.
- `TogglesCanvas` — раздел `Toggles`.
- `DropsCanvas` — раздел `Dropdown`.
- `InputsCanvas` — раздел `Input`.
- `ScrollViewCanvas` — раздел `Scroll View`.
- `Canvas` — общий canvas с `TitleImage` и `TitleText`.
- `EventSystem`, `Main Camera`, `Directional Light`, `Global Volume`.

Все подэкраны изначально активны в сцене, но `MainMenu.Start()` скрывает их и оставляет
видимым главное меню.

## Навигация

- Кнопки главного меню открывают свой экран и скрывают `MainMenuCanvas` (`MainMenu.cs`).
- На каждом экране слева сверху есть кнопка `<` (`BackToMainMenu`) с компонентом
  `ReturnToMainMenuButtonScript`: возвращает главное меню и скрывает текущий экран.
- `MainMenu` находит все `ReturnToMainMenuButtonScript` через `FindObjectsByType` и
  передаёт им себя в `Initialize`.
- Связка «canvas + кнопка перехода» описана сериализуемым классом `Menu[] _menus`.

## Экраны и скрипты

| Экран | Скрипт | Элементы | Поведение |
|---|---|---|---|
| `ButtonsCanvas` | `Buttons.cs` | кнопки `One`, `Two`, `Disable`; текст `ClickedButtonVisualizer` | Клик по `One`/`Two` пишет текст кнопки в визуализатор. `Disable` скрывает обе кнопки. При уходе с экрана (`OnDisable`) кнопки возвращаются, текст сбрасывается на `Press The Button!` |
| `TogglesCanvas` | `Toggles.cs` | переключатели `First`, `Second`, `Third`; текст `CheckedToggleVisualizer` | Включение переключателя снимает остальные (взаимоисключающий выбор) и пишет его подпись в визуализатор. При уходе с экрана все переключатели выключаются, текст сбрасывается на `Toggle The Toggle!` |
| `DropsCanvas` | `DropdownMenu.cs` | `TMP_Dropdown` с пунктами `Option A`, `Option B`, `Option C`; текст `DropedVisualizer` | При смене значения визуализатор показывает выбранный пункт. При уходе с экрана текст сбрасывается на `Drop the drops!` |
| `InputsCanvas` | — | `TMP_InputField` с placeholder `Enter text...` | Демонстрация поля ввода |
| `ScrollViewCanvas` | — | `ScrollRect` с текстом `Lorem ipsum...` и скроллбаром | Демонстрация прокрутки |

Общее:

- `ActionPerformer.cs` (`Assets/Scripts/Util`) — статический помощник
  `PerformActionOnObjects<T>(IEnumerable<T>, Action<T>)`, применяет действие к каждому элементу коллекции.
- `OnDestroy` во всех скриптах снимает добавленные слушатели (`RemoveAllListeners`).

## Запуск

1. Открыть проект в Unity `6000.0.23f1`.
2. Открыть `Assets/Scenes/Menu.unity` и нажать `Play`.

## Структура проекта

- `Assets/Scripts/Menu` — `Buttons.cs`, `DropdownMenu.cs`, `MainMenu.cs`,
  `ReturnToMainMenuButtonScript.cs`, `Toggles.cs`.
- `Assets/Scripts/Util` — `ActionPerformer.cs`.
- `Assets/Scenes` — `Menu.unity`.
- `Assets/Sprites` — спрайты UI (наборы `Decoration`, `Lit UI`, `Rounded UI`, `SF UI`).
- `Assets/TextMesh Pro` — шрифты, шейдеры и ресурсы TMP.
- `Assets/Settings` — настройки URP.
- `Assets/TutorialInfo` — служебные файлы шаблона URP.
- `Packages`, `ProjectSettings` — конфигурация проекта.
