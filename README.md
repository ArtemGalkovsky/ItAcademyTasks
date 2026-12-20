# Lesson 8 — 2D-раннер: параллакс-фон и смена направления

Учебный проект: 2D-сцена с неподвижным персонажем-ниндзя и бесконечным параллакс-фоном
из 12 слоёв. По нажатию (`Space` или клик мыши) персонаж разворачивается, а фон меняет
направление движения. Фон генерируется в `Awake` из префаба `MovementBackgroundTile`
и переиспользует плитки-слои при выходе за границы.

## Стек

- Unity `6000.0.26f1`
- URP `17.0.3`, 2D Renderer (`Renderer2D.asset`), `com.unity.feature.2d 2.0.1`
- Input System `1.11.2` (`activeInputHandler = Both`), uGUI `2.0.0`, Visual Scripting `1.9.4`
- Настройки проекта: `productName = Lesson8`, разрешение по умолчанию `1920 × 1080`

## Сцена

`Assets/Scenes/Game.unity` — единственная сцена, включена в Build Settings.

| Объект | Позиция | Компоненты и настройки |
|---|---|---|
| `Ninja Idle` | `(0, -2.89, 0)` | `SpriteRenderer` (спрайт `SNinja_nosword_idle 1`, слой `Default`, order `0`), `Animator` (контроллер `Ninja Idle`, `Apply Root Motion = false`), `Rigidbody2D`, `CapsuleCollider2D`, `PlayerMovement` (`_movementDirection = 1`) |
| `Main Camera` | `(0, 0, -10)` | `Camera` (ортографическая, `size = 5`, фон `(0.192, 0.302, 0.475)`, `near = 0.3`, `far = 1000`), URP Additional Camera Data, `AudioListener`; тег `MainCamera` |
| `Global Light 2D` | `(0, 0, 0)` | `Light2D` типа Global, цвет белый, `intensity = 1` |
| `Background` | `(0, 0, 0)`, слой `Background` (6) | `BackgroundGenerator` (`_mainCamera = null` → берётся `Camera.main`, `_backgroundParent` = этот объект, `_backgroundTilePrefab` = `MovementBackgroundTile`, `_newBackgroundPrefabYOffset = 2`, `_extraBackgroundPrefabsCount = 4`), `BackgroundParallaxMovement` (`_backgroundSpeedMultiplier = 7`), `Bootstrap` |
| `GameController` | `(-4.224, 2.483, -0.273)` | ссылки на `PlayerMovement` и `BackgroundParallaxMovement` |

`Ninja Idle`:

- `Rigidbody2D`: `Dynamic` (`Body Type = Dynamic`), `mass = 1`, `gravityScale = 1`,
  `Linear Damping = 0`, `Angular Damping = 0.05`, `Constraints = Freeze Rotation`,
  `Interpolate = None`, `Collision Detection = Discrete`.
- `CapsuleCollider2D`: `offset = (-0.099, -0.015)`, `size = (0.657, 2.112)`,
  направление вертикальное, `isTrigger = false`.

## Управление

| Действие | Action | Привязка |
|---|---|---|
| Сменить направление | `Movement/ChangeDirection` (Button) | `<Pointer>/press`, `<Keyboard>/space` |

Отдельного `PlayerInput`-компонента нет: `PlayerMovement` сам создаёт `new PlayerActions()`
в `Awake()` и вызывает `Enable()`.

## Префаб `MovementBackgroundTile.prefab`

Корень `MovementBackgroundTile` (компонент-маркер `BackgroundTilePrefab`) и 12 дочерних
слоёв. У каждого слоя `SpriteRenderer` (сортировочный слой `Background`) и
`MovementBackgroundSpriteProperties` (скорость слоя).

| Слой | Sorting Order | Скорость (`_speed`) |
|---|---|---|
| `Layer_0011_0` | 0 | 0 |
| `Layer_0010_1` | 1 | 0 |
| `Layer_0009_2` | 2 | 0 |
| `Layer_0008_3` | 3 | 0.3 |
| `Layer_0006_4` | 4 | 0.4 |
| `Layer_0004_Lights` | 4 | 0.4 |
| `Layer_0005_5` | 5 | 0.5 |
| `Layer_0003_6` | 6 | 0.6 |
| `Layer_0002_7` | 7 | 0.8 |
| `Layer_0007_Lights` | 7 | 0.8 |
| `Layer_0001_8` | 8 | 0.9 |
| `Layer_0000_9` | 9 | 1 |

Все слои — изображения `928 × 793` px, `spritePixelsToUnits = 50`, `filterMode = Point`,
итого `18.56 × 15.86` мировых единиц, локальная позиция `(0, 0, 0)`.
Префаб создаётся с `y = 2`, поэтому покрывает примерно `y ∈ [-5.93, 9.93]` при камере
`y ∈ [-5, 5]`.

## Скрипты и механика

- `BackgroundGenerator.Generate()`:
  - подставляет `Camera.main`, если `_mainCamera == null`, и `transform`, если `_backgroundParent == null`;
  - берёт ширину тайла у первого `SpriteRenderer` в детях префаба:
    `textureRect.width / pixelsPerUnit` (≈ `18.56`);
  - ширина экрана в мире: `2 * orthographicSize * aspect`;
  - число плиток: `ceil(ширинаЭкрана / ширинаТайла) + _extraBackgroundPrefabsCount` (4);
  - первый X: `-totalWidth / 2 + tileWidth / 2`;
  - инстанцирует плитки с шагом `tileWidth` на высоте `_newBackgroundPrefabYOffset = 2`;
  - для каждой плитки создаёт `BackgroundTileContainer`: `MinX = x - width`,
    `StartX = x`, `MaxX = x + width`, и собирает все `MovementBackgroundSpriteProperties`
    её дочерних слоёв.
- `BackgroundParallaxMovement`:
  - `Initialize(containers)` включает движение (`_isInitialized = true`);
  - в `Update()` для каждого слоя каждой плитки:
    `movementX = -BackgroundSpeed * _backgroundSpeedMultiplier * _movementDirection * Time.deltaTime`;
    если `position.x > MaxX` или `position.x < MinX` — слой телепортируется в
    `(StartX, текущий Y)`; иначе сдвигается через `transform.Translate(movementX * Vector3.right)`;
  - `SetMovementDirection(direction)` преобразует знак в `+1`, `-1` или `0`.
- `Bootstrap.Awake()`: вызывает `BackgroundGenerator.Generate()` и передаёт результат
  в `BackgroundParallaxMovement.Initialize()`.
- `PlayerMovement`:
  - в `Awake()` создаёт и включает `PlayerActions`;
  - на `Movement/ChangeDirection.performed`: `_movementDirection *= -1`, вызывает событие
    `PlayerDirectionChanged(_movementDirection)` и отражает персонажа через
    `transform.localScale = (-localScale.x, localScale.y)`;
  - в `OnDestroy()` вызывает `Disable()`.
- `GameController.Awake()` подписывается на `PlayerMovement.PlayerDirectionChanged`
  и передаёт направление в `BackgroundParallaxMovement.SetMovementDirection()`.

Начальное направление персонажа (`+1`) и фона (`+1`) совпадает; при первом нажатии оба
меняются на `-1`, фон начинает двигаться вправо, персонаж отражается.

## Анимации и атласы

- `Assets/Animations/Ninja Idle.controller` — один слой `Base Layer`, один параметр-less
  стейт `Run` (стейт по умолчанию), переходов нет.
- `Run.anim` — 9 кадров (`SNinja_nosword_run 01..09`), шаг `0.05 с` (20 FPS), длительность
  `0.45 с`, зациклен (`Loop Time`).
- `Idle.anim` — 6 кадров, 10 FPS, `0.6 с`, зациклен; в контроллере и сцене не используется.
- `Assets/Atlases/PlayerRunAtlas.spriteatlasv2` — упакованы спрайты бега ниндзя.
- `Assets/Atlases/BackgroundAtlas.spriteatlasv2` — упакованы 12 слоёв фона.
- Спрайт ниндзя: `1024 × 512` px, `spritePixelsToUnits = 100`, `filterMode = Bilinear`.

## Запуск

1. Открыть проект в Unity `6000.0.26f1`.
2. Открыть `Assets/Scenes/Game.unity` и нажать `Play`.
3. `Space` или клик мышью — развернуть персонажа и поменять направление движения фона.

## Структура проекта

- `Assets/Scripts/Background` — `BackgroundGenerator.cs`, `BackgroundParallaxMovement.cs`,
  `BackgroundTilePrefab.cs`, `Bootstrap.cs`, `MovementBackgroundSpriteProperties.cs`.
- `Assets/Scripts/Game` — `GameController.cs`.
- `Assets/Scripts/Player` — `PlayerMovement.cs`.
- `Assets/Input` — `PlayerActions.inputactions`, `PlayerActions.cs` (сгенерированная обёртка),
  `InputSystem_Actions.inputactions`.
- `Assets/Animations` — `Idle.anim`, `Run.anim`, `Ninja Idle.controller`.
- `Assets/Atlases` — `PlayerRunAtlas.spriteatlasv2`, `BackgroundAtlas.spriteatlasv2`.
- `Assets/Prefabs` — `MovementBackgroundTile.prefab`.
- `Assets/Scenes` — `Game.unity`.
- `Assets/Free Pixel Art Forest` — исходные PNG-слои фона (12 файлов).
- `Assets/Ninja Files` — спрайты ниндзя, фейерболы, предметы и исходники.
- `Assets/Settings` — URP/2D Renderer и шаблон сцены.

## Известные недочёты

- **Персонаж падает под гравитацией.** У `Ninja Idle` стоит `Rigidbody2D` с `Body Type = Dynamic`
  и `gravityScale = 1`, а в сцене нет ни одного пола/статического коллайдера — только
  `CapsuleCollider2D` на самом персонаже. `PlayerMovement` физику не используется. В Play-режиме
  ниндзя падает вниз за пределы кадра; `Rigidbody2D`/`CapsuleCollider2D` здесь лишние
  (нужен `Kinematic`/`gravityScale = 0` или удаление физики).
- **Idle-анимация не подключена.** Контроллер называется `Ninja Idle`, но его единственный
  и дефолтный стейт — `Run`; `Idle.anim` (6 кадров) не ссылается ни из контроллера, ни из сцены.
  Начальный спрайт `idle 1` в `SpriteRenderer` будет сразу заменён кадром `Run` при старте.
  Параметров/переходов для переключения Idle/Run нет.
- **Начальное направление продублировано.** `PlayerMovement._movementDirection` и
  `BackgroundParallaxMovement._movementDirection` независимо инициализируются `1`, события
  при старте нет. Если поменять одно значение в инспекторе, персонаж и фон разойдутся
  до первого нажатия (в сцене оба равны `1`).
- **Null-проверки без выхода из метода.**
  - `BackgroundGenerator.Generate()`: при `_backgroundTilePrefab == null` пишет `Debug.Log`
    и продолжает выполнение → `NullReferenceException` в `GetFirstBackgroundImageWidth`;
    при отсутствии `SpriteRenderer` пишет `LogError`, но сразу обращается к
    `spriteRenderer.sprite`; при отсутствии камеры с тегом `MainCamera` после подстановки
    `Camera.main` будет `NullReferenceException` в расчёте ширины экрана.
  - `GameController.Awake()`: при `_playerMovement == null` пишет ошибку, но сразу вызывает
    `_playerMovement.PlayerDirectionChanged.AddListener(...)` → `NullReferenceException`.
    Также нет отписки от события в `OnDestroy()`.
- **Ресурсы Input Actions.** `PlayerMovement.OnDestroy()` вызывает только `Disable()`,
  но не `Dispose()`/`Destroy(asset)` у `PlayerActions`; подписка-лямбда не отписывается
  (спасает только `Disable()`).
- **Фон рассчитан на стартовый aspect.** Количество плиток и их позиции вычисляются один раз
  в `Awake()` по текущему `aspect` камеры и мировой позиции `0`; при изменении пропорций окна
  или перемещении камеры фон не перегенерируется (запас в 4 плитки лишь частично страхует).
- **Фон — жёсткая плитка.** Ширина берётся только у первого `SpriteRenderer` и предполагает,
  что все 12 слоёв имеют одинаковую ширину (сейчас все `928 px`). Горизонтальная бесшовность
  не гарантируется: слой просто повторяется с шагом своей ширины, а слои с разной скоростью
  заворачиваются в разные моменты; позиция слоя сбрасывается в `StartX` при выходе за
  `MinX`/`MaxX`.
- **Разный пиксельный масштаб.** Фон: PPU `50`, `filterMode = Point`; ниндзя: PPU `100`,
  `filterMode = Bilinear`. В сцене нет `Pixel Perfect Camera`, поэтому возможны нецелые
  масштабы и размытие спрайта ниндзя.
- **Мелочи.** В `BackgroundTileContainer` конструктор сначала создаёт
  `new List<MovementBackgroundSpriteProperties>()`, а затем `AddBackgroundSpritesProperties`
  заменяет его новым списком (лишняя аллокация). `BackgroundParallaxMovement` — `internal`
  класс, хотя висит компонентом на объекте сцены. Индекс в цикле `Generate()` — `ushort`,
  при числе плиток больше 65535 произойдёт переполнение (нереалистично, но без проверки).
