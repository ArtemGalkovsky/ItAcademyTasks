# Lesson 3 — Витрина корабля: Input System, ScriptableObject и UI

Учебный проект: просмотр космических кораблей из набора StarSparrow — переключение моделей,
перекраска, смена ракурса камеры и вращение корабля движением мыши.

## Стек

- Unity `6000.0.23f1`, URP `17.0.3`, uGUI `2.0.0`, TextMesh Pro, Input System `1.11.1`
- Платформа: Windows (отдельной сборки в ветке нет)

## Сцена

`Assets/Scenes/HomeWork.unity` — единственная сцена в ветке.

### Иерархия

- `ShipViewCamera` — камера, рендерящая корабль в `Assets/Textures/ShipViewRenderTexture.renderTexture`.
- `Main Camera`, `Directional Light`, `EventSystem`.
- `ShipChanger` — компоненты `ShipSwapper` и `ShipColorer`.
- Четыре экземпляра кораблей из `Assets/StarSparrow/Prefabs/Examples`:
  `StarSparrow2`, `StarSparrow3`, `StarSparrow4`, `StarSparrow9` (на каждом `ShipRotationOnPress`).
  Все размещены в `(0, 0, 6)` с поворотом `180°` по Y; в сцене активен `StarSparrow3`.
- `Canvas`:
  - `SelectButtons`: `SelectPrevious` (`<`) и `SelectNext` (`>`).
  - `ColorButtons`: цветные кнопки `Red`, `Blue`, `Yellow`, `Green`.
  - `ShipViewBox`: `ShipView` (`RawImage` с `ShipViewRenderTexture`) и кнопки ракурсов
    `TopView` (`Up`), `BottomView` (`Down`), `FrontView` (`Face`), `LeftVIew` (`Left`).
  - `RotateWithTouchIcon` — иконка-подсказка вращения (`Assets/Images/rotate_with_touch-removebg-preview.png`).

## Управление

- `SelectPrevious` / `SelectNext` — переключение корабля по кругу.
- `Red`, `Blue`, `Yellow`, `Green` — перекраска текущего корабля.
- `TopView`, `BottomView`, `FrontView`, `LeftVIew` — перемещение `ShipViewCamera` к выбранному ракурсу.
- Удержание указателя (`<Pointer>/press`) и движение по горизонтали — вращение текущего корабля.

## Скрипты и компоненты

| Файл | Компонент | Назначение |
|---|---|---|
| `ShipSwapper.cs` | `ShipSwapper` | Хранит `_ships[]` и кнопки `SelectNext`/`SelectPrevious`. В `Awake` проверяет, что список не пуст, прячет все корабли и вызывает `SelectNextShip()` — первым показывается `StarSparrow3` (индекс 1). Переключение идёт по кругу |
| `ShipColorer.cs` | `ShipColorer` (`[RequireComponent(typeof(ShipSwapper))]`) | В `Start` берёт `Image.color` у каждой кнопки цвета и по клику назначает этот цвет всем материалам `MeshRenderer` текущего корабля (`CurrentShip`) |
| `ShipRotationOnPress.cs` | `ShipRotationOnPress` | Включает Input Actions `Rotate` и `MousePosition`; пока зажата кнопка (`performed`/`canceled`), в `Update` вращает объект: `delta.x * rotationSensitivity * Vector3.up` |
| `CameraShipView.cs` | `CameraShipView` | Список `View[]`: кнопка + позиция + поворот камеры. Применяет начальный вид (`_initialViewIndex = 0`) и вешает переключение на кнопки. Класс `View` сериализуемый |
| `ShipRotationConfig.cs` | `ScriptableObject` | Настройка чувствительности вращения; создаётся через `Create > Scriptable Objects > ShipRotationConfig` |

### Ракурсы камеры (`CameraShipView._views`)

| Индекс | Кнопка | Позиция | Поворот (Euler) |
|---|---|---|---|
| 0 (начальный) | `TopView` (`Up`) | `(0, 3, 7)` | `(90, 180, 0)` |
| 1 | `BottomView` (`Down`) | `(0, -3, 7)` | `(-90, 0, 0)` |
| 2 | `FrontView` (`Face`) | `(0, -4, -2)` | `(0, 0, 0)` |
| 3 | `LeftVIew` (`Left`) | `(-12, -4, 6)` | `(0, 90, 0)` |

### Input System и конфигурация

- `Assets/InputSystem/ShipPreviewActions.inputactions` — две карты действий:
  - `Rotate`: action `Rotate` (Button), привязка `<Pointer>/press`;
  - `MousePosition`: action `MousePosition` (Value, `Vector2`), привязка `<Pointer>/delta`.
- `Assets/InputSystem/ShipPreviewActions.cs` — сгенерированная обёртка (`InputActionCodeGenerator`).
- `Assets/Scriptables/ShipRotationConfig.asset` — экземпляр конфигурации с `_rotationSensitivity = 0.1`.

## Запуск

1. Открыть проект в Unity `6000.0.23f1`.
2. Открыть `Assets/Scenes/HomeWork.unity` и нажать `Play`.

Примечание: в `ProjectSettings/EditorBuildSettings.asset` указан путь
`Assets/Scenes/ClassWork.unity`, которого нет в ветке, поэтому сцену `HomeWork` нужно открывать вручную.

## Структура проекта

- `Assets/Scripts/HomeWork` — `CameraShipView.cs`, `ShipColorer.cs`, `ShipRotationOnPress.cs`, `ShipSwapper.cs`.
- `Assets/Scriptables` — `ShipRotationConfig.cs` и `ShipRotationConfig.asset`.
- `Assets/InputSystem` — `ShipPreviewActions.inputactions`, `ShipPreviewActions.cs`, шаблонный `InputSystem_Actions.inputactions`.
- `Assets/Scenes` — `HomeWork.unity`.
- `Assets/Textures` — `ShipViewRenderTexture.renderTexture`.
- `Assets/Images` — `rotate_with_touch-removebg-preview.png`.
- `Assets/Materials/ClassWork` — `Material1.mat` (в сцене не используется).
- `Assets/StarSparrow` — набор моделей, материалов и префабов кораблей.
- `Assets/TextMesh Pro`, `Assets/Settings`, `Assets/TutorialInfo` — ресурсы UI, настройки URP и файлы шаблона.
- `Packages`, `ProjectSettings` — конфигурация проекта.
