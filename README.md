# Lesson 9 — 2D-платформер: меню, здоровье, враги и финиш

Учебный проект: 2D-платформер на Unity. Главное меню запускает уровень, уровень собирается
в `Awake` из префабов `Player` и `Level`. В уровне есть платформы и ступени, 19 падающих
красных мячей, краб с разрушаемой оболочкой, нажимная плита, поднимающая стену, вращающаяся
катапульта и финишный флаг. Здоровье игрока отображается полосой UI; при смерти или касании
финиша игра через 1.5 секунды возвращает в главное меню.

## Стек

- Unity `6000.0.26f1`
- URP `17.0.3`, 2D Renderer (`Renderer2D.asset`), `com.unity.feature.2d 2.0.1`
- Cinemachine `3.1.2`, Input System `1.11.2` (`activeInputHandler = Both`)
- uGUI `2.0.0`, TextMesh Pro, Visual Scripting `1.9.4`

В Build Settings две сцены: `Game` (индекс 0) и `MainMenu` (индекс 1).

## Сцены и поток игры

`MainMenu.unity` → (`MainMenu.PlayButton.StartGame()`) → `Game.unity` →
(`Game.GameEndController.EndGame()`) → `MainMenu.unity`.

### `Assets/Scenes/MainMenu.unity`

| Объект | Компоненты и настройки |
|---|---|
| `Main Camera` | `Camera` (ортографическая, `size = 5`, фон `(0.192, 0.302, 0.475)`), `AudioListener`, тег `MainCamera` |
| `Canvas` | Screen Space Overlay, `CanvasScaler` (`Scale With Screen Size`, `1920 × 1080`, match `0` — по ширине), `GraphicRaycaster` |
| `BackgroundImage` | `Image` на весь экран, цвет `(0.842, 0.392, 0.392)`, без спрайта |
| `StartGameButton` | `Image` (стандартный UI-спрайт), `Button` (Color Tint); в `OnClick` постоянный вызов `MainMenu.PlayButton.StartGame` |
| `Text (TMP)` | дочерний у кнопки, текст `START!`, `LiberationSans SDF`, цвет `(0.196, 0.196, 0.196)` |
| `EventSystem` | `InputSystemUIInputModule` |

`PlayButton` (`_gameSceneName = Game`) загружает сцену `Game` по имени.

### `Assets/Scenes/Game.unity`

В сцене на старте только контроллеры, камера, свет и UI; `Player` и `Level` создаются в
`GameStarter.Awake()`.

| Объект | Компоненты и настройки |
|---|---|
| `GameController` | `GameStarter` (`_player` = префаб `Player`, `_level` = префаб `Level`, `_playerSpawnPoint` = `PlayerSpawnPoint`, `_gameEndController`, `_playerHealthVisualizer`) и `GameEndController` (`_mainMenuSceneName = MainMenu`, `_secondsToEndGame = 1.5`) |
| `Main Camera` | `Camera` (ортографическая, `size = 5`, фон `(0.192, 0.302, 0.475)`), `AudioListener`, URP Additional Camera Data, `CinemachineBrain` (`DefaultBlend`: Ease In Out, `Time = 2`) |
| `Global Light 2D` | `Light2D` типа Global, белый, `intensity = 1` |
| `PlayerSpawnPoint` | позиция `(0, 1, 0)` |
| `Canvas` | Screen Space Overlay, `CanvasScaler` (`Scale With Screen Size`, `800 × 600`, match `0`), `GraphicRaycaster` |
| `PlayerHealth` (Slider) | `Slider` (`min = 0`, `max = 1`, `fillRect` = `Fill`), `PlayerHealthVisualizer`; якорь top-left, позиция `(5.1, 0)`, размер `98.55 × 39.67` |
| `Background` → `Fill Area` → `Fill` | фон полосы (стандартный UI-спрайт, белый) и красная заливка `(1, 0, 0)` |
| `EventSystem` | `InputSystemUIInputModule` |

`GameStarter.Awake()`:
1. Создаёт `Player` в `_playerSpawnPoint.position`.
2. Передаёт `PlayerHealth` ссылку на `GameEndController`.
3. Создаёт `Level` в позиции `(0, 0, 0)`.
4. Передаёт `PlayerHealthVisualizer` компонент `PlayerHealth`.

### `Assets/Prefabs/Player.prefab`

Корень `Player` (в префабе позиция `(26.44, 12.69, 0)`, в игре переопределяется спавном):

| Компонент | Параметры |
|---|---|
| `SpriteRenderer` | встроенный спрайт `Square`, цвет `(0.887, 0.286, 0.286)` |
| `Rigidbody2D` | `Dynamic`, `mass = 70`, `gravityScale = 1`, `Linear Damping = 0`, `Angular Damping = 0.05`, `Constraints = Freeze Rotation`, `Interpolate = None`, `Collision Detection = Discrete` |
| `CapsuleCollider2D` | `size = (1, 2)`, `offset = (0, 0)`, `isTrigger = false`, материал `PlayerPhysicalMaterial` |
| `PlayerInput` | Создаёт и включает `PlayerInputActions`, отключает в `OnDestroy` |
| `PlayerMovement` | `_speed = 300` |
| `PlayerGroundedChecker` | `_canJumpFromLayerMask` = слой `CanJumpFrom` (6), `_raycastRadiusLength = 0.2`, `_raycastOffsetFromPlayerCenter = (0, -1, 0)` |
| `PlayerJump` | `_jumpImpulseForce = 700` |
| `PlayerHealth` | `_initialHealth = 100` |

`PlayerPhysicalMaterial`: `friction = 0`, `bounciness = 0`, оба combine-режима `3`.

Дочерний объект `PlayerFollowCamera` (`(0, 2, -10)`):

- `CinemachineCamera` — `Target = Player`, `Lens`: `FieldOfView = 34`, `OrthographicSize = 5`,
  `Near = 0.3`, `Far = 1000`;
- `CinemachineFollow` — `FollowOffset = (0, 2, -10)`, `PositionDamping = (1, 0.3, 1)`,
  `BindingMode = 0`;
- компонент Pan/Tilt: `Pan` с `Recentering` (`Enabled = true`, `Wait = 0.3`, `Time = 1`),
  `Tilt` с `Recentering` (`Enabled = false`).

`Main Camera` сцены не является камерой игрока — её ведёт `CinemachineBrain` по виртуальной
камере `PlayerFollowCamera`.

### `Assets/Prefabs/Level.prefab`

Корень `Level` с двумя вложенными экземплярами: `Chunk1` и `Chunk2`, оба в `(0, 0, 0)`.

### `Assets/Prefabs/Chunk1.prefab`

Основные объекты (слой `CanJumpFrom` (6), если не указано иное):

- `Land` — платформа `(18.474, -10.434)`, масштаб `(56.246, 12.439)`.
- `Land (1)` — `(86.129, -10.59)`, масштаб `(26.667, 12.439)`.
- `Land (2)` — нижняя площадка `(58.72, -21.47)`, масштаб `(49.705, 12.439)`.
- `WallLeft` — левая стена `(-23.073, 10.265)`, масштаб `(29.307, 54.302)`.
- `Square`, `Square (1)..(4)` — ступени-блоки `1 × 1` в точках `(6.49, -0.66)`,
  `(11.09, 1.36)`, `(15.15, 3.41)`, `(19.69, 5.79)`, `(22.58, 8.62)`.
- `Square (5)` — наклонный трамплин `(35.524, 9.271)`, масштаб `(23.615, 1)`, поворот `-5.5°`.
- `Ball` и `Ball (1)..(19)` — 19 красных мячей: тег `RedBall`, `CircleCollider2D`
  (`radius = 0.5`, масштаб `2`), `Rigidbody2D` (`Dynamic`, `mass = 100`, `gravityScale = 1`),
  цвет `(0.849, 0.325, 0.325)`.
- `PlayerPlate` — `PlayerOnlyPlate`: `BoxCollider2D`-триггер (`size = (1, 1)`, масштаб
  `(-2.486, 0.246)`), `_movementSpeed = 0.3`, `_isOneUse = true`,
  `_localYMovementOnPress = -0.3`. Событие `_onPlatePressed` вызывает
  `VerticalWallMovement.Move(10.0)` (в сериализованных данных указан тип `Level.VerticalWall`).
- `VerticalWall` — `VerticalWallMovement`: `BoxCollider2D` (`size = (1, 1)`, масштаб
  `(-1.335, 12.663)`), стартовая позиция `(46.57, 14.8)`, `_movementSpeed = 1`,
  `_movementYRange = (0, 10)`.
- `Crab` — слой `Default` (0): `Rigidbody2D` (`Dynamic`, `mass = 1`, `gravityScale = 1`,
  `Constraints = Freeze Rotation`), `CircleCollider2D` (`radius = 0.5`),
  `CrabMovement` (`_points = [CrabPoint1, CrabPoint2]`, `_startPointIndex = 0`,
  `_movementSpeed = 150`, `_minDistanceToPointToSelectNext = 0.03`), `CrabLogic`
  (`_crabShell` = дочерний `Shell`).
  - `Shell` — дочерний объект краба: масштаб `(1.1, 1.1, 1.1)`, `CircleCollider2D`
    (`radius = 0.5`), `CrabShell` (`_redBallTag = RedBall`, `_damage = 34`,
    `_hitCooldownSeconds` по умолчанию `1`), оранжевый цвет `(1, 0.518, 0)`,
    `Sorting Order = -1`.
  - `CrabPoint1` — `(47.39, -15.22)`, `CrabPoint2` — `(71.95, -15.09)`.

### `Assets/Prefabs/Chunk2.prefab`

- `Catapult` — слой `Default`: `Rigidbody2D` (`Dynamic`, `mass = 1`, `gravityScale = 1`),
  `CapsuleCollider2D` (`size = (1, 2)`), позиция `(101.515, -3.271)`, зелёный цвет.
- `Engine` — слой `Default`: `Rigidbody2D` (`Kinematic`), `CircleCollider2D` (`radius = 0.5`),
  `HingeJoint2D`: `connectedRigidbody = Catapult`, `Enable Collision = false`,
  `Auto Configure Connected Anchor = true`, `Anchor = (0, 0)`,
  `Connected Anchor = (0.015, 0.871)`, `Use Motor = true`, `Motor Speed = -1000`,
  `Max Motor Force = 100000`, `Use Limits = false`.
- `Land (1)` — `(90.378, -10.59)`, масштаб `(35.166, 12.439)`.
- `Land (3)` — нижняя площадка `(119.9, -40.8)`, масштаб `(26.667, 12.439)`.
- `Land (4)` — `(119.1, -2.8)`, масштаб `(26.667, 20.418)`.
- `FinishFlagRod` — `(125.199, 8.959)`, масштаб `(0.203, 3.818)`, `BoxCollider2D`,
  `FinishFlagLogic`; белый.
- `FinishFlag` — дочерний к `FinishFlagRod`: локальная позиция `(4.723, 0.383)`, масштаб
  `(-8.446, 0.234)`, `BoxCollider2D`, `FinishFlagLogic`; зелёный.

## Управление

| Действие | Карта/Action | Привязка |
|---|---|---|
| Движение по X | `Movement/Move` (Value, 1D Axis) | `A` (negative), `D` (positive) |
| Прыжок | `Jump/Jump` (Button) | `Space` |

В меню: кнопка `START!` (клик мышью). `InputSystemActions` (`InputSystem_Actions`)
используется `EventSystem` для UI.

## Скрипты и механика

- `Player/PlayerInput`: обёртка над `PlayerInputActions`. `Initialize()` идемпотентна:
  создаёт и включает действия один раз; `OnDestroy()` вызывает `Disable()`.
- `Player/PlayerMovement`: в `FixedUpdate()` читает `Movement/Move` и выставляет
  `linearVelocity.x = input * Time.fixedDeltaTime * _speed` (`300 * 0.02 = 6` ед/с при 50 Гц),
  сохраняя `linearVelocity.y`.
- `Player/PlayerJump`: подписывается на `Jump/Jump.performed`; при
  `PlayerGroundedChecker.CheckIfGrounded()` добавляет `700 * Vector2.up` с
  `ForceMode2D.Impulse`.
- `Player/PlayerGroundedChecker`: `Physics2D.OverlapCircle(transform.position + offset, 0.2,
  CanJumpFrom)` возвращает `true`, если круг у ног пересекает коллайдер слоя `CanJumpFrom`.
- `Player/PlayerHealth`: хранит `_currentHealth` и `MaxHealth`; `TakeDamage(damage)` уменьшает
  здоровье, вызывает событие `PlayerHealthChanged`, затем `CheckIfDead()`; при здоровье `<= 0`
  вызывает `GameEndController.EndGame()`.
- `Canvas/PlayerHealthVisualizer`: в `Awake()` ставит `Slider.value = 1`; в
  `SetPlayerHealthComponent()` подписывается на `PlayerHealthChanged`, в обработчике ставит
  `Slider.value = health / MaxHealth`; в `OnDestroy()` отписывается.
- `GameControllers/GameStarter`: создаёт игрока и уровень, связывает `GameEndController` и
  `PlayerHealthVisualizer`.
- `GameControllers/GameEndController.EndGame()`: пишет `GAME OVER!`, запускает корутину,
  ждёт `_secondsToEndGame = 1.5` секунды и загружает `MainMenu`.
- `Level/FinishFlag/FinishFlagLogic`: в `OnCollisionEnter2D` при касании игрока
  (`PlayerHealth`) находит `GameEndController` через `FindFirstObjectByType` и вызывает
  `EndGame()`.
- `Level/Plates/PlayerOnlyPlate`: в `OnTriggerEnter2D` принимает только объект с `PlayerInput`,
  при первом срабатывании (при `_isOneUse = true` повторные входы игнорируются) вызывает
  `_onPlatePressed` и запускает `StartMovingTo(-0.3)`; в `OnTriggerExit2D` при
  `_isOneUse = false` возвращает плиту в `0`.
- `Level/Utils/SmoothMovement`: в `Awake()` запоминает `InitialPosition`; корутина
  `StartMovingTo(targetYOffset)` каждый `WaitForEndOfFrame` увеличивает
  `TimeSinceTargetChanged` на `Time.deltaTime * _movementSpeed`, ограничивает его `[0, 1]`
  и сдвигает `transform.position.y` к `InitialPosition.y + targetYOffset` через
  `Mathf.MoveTowards` с шагом `TimeSinceTargetChanged`.
- `Level/VerticalWall/VerticalWallMovement.Move(targetOffsetY)`: ограничивает цель диапазоном
  `_movementYRange`, останавливает старые корутины и запускает `StartMovingTo`.
- `Enemies/SimpleHorizontalMovementBetweenPoints`: в `FixedUpdate()` сравнивает X текущей
  позиции с X точки `_points[_nextPointIndex]`; при расстоянии меньше `_minDistanceToPointToSelectNext`
  переключает точку, иначе задаёт
  `linearVelocity = (Mathf.Sign(xDiff) * _movementSpeed * Time.fixedDeltaTime, currentY)`.
- `Enemies/Crab/CrabMovement`: пустой наследник `SimpleHorizontalMovementBetweenPoints`.
- `Enemies/Crab/CrabLogic`: при столкновении с `PlayerHealth`, если `_crabShell == null`,
  уничтожает объект краба.
- `Enemies/Crab/CrabShell`: при столкновении с объектом тега `RedBall` уничтожает оболочку;
  в `OnCollisionStay2D` с игроком наносит `_damage = 34` не чаще раза в
  `_hitCooldownSeconds = 1` секунду.
- `MainMenu/PlayButton.StartGame()`: `SceneManager.LoadScene(_gameSceneName)`.

## Структура проекта

- `Assets/Scripts/Canvas` — `PlayerHealthVisualizer.cs`.
- `Assets/Scripts/Enemies` — `SimpleHorizontalMovementBetweenPoints.cs`.
- `Assets/Scripts/Enemies/Crab` — `CrabLogic.cs`, `CrabMovement.cs`, `CrabShell.cs`.
- `Assets/Scripts/GameControllers` — `GameEndController.cs`, `GameStarter.cs`.
- `Assets/Scripts/Level` — `FinishFlag/FinishFlagLogic.cs`, `Plates/PlayerOnlyPlate.cs`,
  `Utils/SmoothMovement.cs`, `VerticalWall/VerticalWallMovement.cs`.
- `Assets/Scripts/MainMenu` — `PlayButton.cs`.
- `Assets/Scripts/Player` — `PlayerGroundedChecker.cs`, `PlayerHealth.cs`, `PlayerInput.cs`,
  `PlayerJump.cs`, `PlayerMovement.cs`.
- `Assets/Input` — `PlayerInputActions.inputactions`, `PlayerInputActions.cs`,
  `InputSystem_Actions.inputactions`.
- `Assets/Prefabs` — `Player.prefab`, `Level.prefab`, `Chunk1.prefab`, `Chunk2.prefab`.
- `Assets/Scenes` — `MainMenu.unity`, `Game.unity`.
- `Assets/Materials` — `PlayerPhysicalMaterial.physicsMaterial2D`.
- `Assets/Settings` — настройки URP/2D Renderer и шаблон сцены.

## Запуск

1. Открыть проект в Unity `6000.0.26f1`.
2. Открыть `Assets/Scenes/MainMenu.unity` и нажать `Play`.
3. Нажать `START!`, пройти уровень: `A`/`D` — движение, `Space` — прыжок; плита поднимает
   стену, красные мячи сбивают оболочку краба, финишный флаг завершает уровень и возвращает
   в меню. При нулевом здоровье игра также возвращает в меню через 1.5 секунды.

## Известные недочёты

- **Порядок сцен в Build Settings.** Первой включена `Game`, второй — `MainMenu`. Собранная
  игра стартует сразу с уровня, а не с меню; чтобы стартовать с меню, `MainMenu` нужно
  поставить первой. В редакторе при запуске вручную из `MainMenu` всё работает.
- **`SmoothMovement` не сбрасывает `TimeSinceTargetChanged`.** После первого завершения
  корутины значение равно `1.0`; любой повторный вызов `StartMovingTo` (например, возврат
  плиты при `_isOneUse = false` или повторный `VerticalWallMovement.Move`) сразу выходит из
  цикла `while (TimeSinceTargetChanged < 1.0f)` и ничего не двигает. Кроме того,
  `MoveTowards` использует `TimeSinceTargetChanged` как `maxDelta` без умножения на
  `Time.deltaTime`, поэтому суммарный путь и время движения зависят от FPS. Несмотря на имя
  `_localYMovementOnPress`, движение идёт по мировому Y.
- **Несоответствие типа в `PlayerOnlyPlate._onPlatePressed`.** В постоянном вызове указан
  тип `Level.VerticalWall, Assembly-CSharp`, а фактический класс называется
  `Level.VerticalWallMovement`; в Unity это может привести к предупреждению/непривязке
  события после переименования класса.
- **Проверка земли слишком широкая.** `PlayerGroundedChecker` использует
  `Physics2D.OverlapCircle` по маске слоя `CanJumpFrom` без проверки нормали и без
  исключения триггеров. В проекте `Queries Hit Triggers = 1` и `Queries Start In Colliders = 1`,
  поэтому «землёй» считаются не только платформы, но и триггер `PlayerPlate`, красные мячи
  и боковые стенки `VerticalWall`, если круг у ног их касается.
- **`PlayerPlate` — только триггер.** У плиты нет твёрдого коллайдера: игрок физически
  проваливается сквозь неё; стоять/прыгать с неё можно только потому, что `OverlapCircle`
  считает триггер землёй.
- **`PlayerMovement` перезаписывает горизонтальную скорость.** Каждый `FixedUpdate`
  `linearVelocity.x` жёстко задаётся как `input * Time.fixedDeltaTime * _speed`
  (`300 * 0.02 = 6` ед/с). Внешние импульсы/отбрасывания по X теряются; скорость зависит от
  `Time.fixedDeltaTime`; управление в воздухе такое же, как на земле.
- **`PlayerJump` и `PlayerInput` не освобождают ресурсы.** `PlayerJump` не отписывается от
  `Jump.performed` в `OnDestroy()`, а `PlayerInput.OnDestroy()` вызывает только `Disable()`
  без `Dispose()`/`Destroy(asset)` у `PlayerInputActions` (спасает только то, что действия
  выключены до финализатора).
- **`GameStarter` без безопасных null-проверок.** При `_player == null` пишется `Debug.Log`
  и выполнение продолжается: `playerHealth` остаётся `null`, а
  `PlayerHealthVisualizer.SetPlayerHealthComponent(null)` затем падает с
  `NullReferenceException`. `_playerSpawnPoint` вообще не проверяется на `null`
  (`_playerSpawnPoint.position`). При `_gameEndController == null` игрок остаётся без
  контроллера завершения игры; при `_level == null` уровень просто не создаётся.
- **`PlayerHealthVisualizer.SetPlayerHealthComponent` без выхода после ошибки.** При
  `playerHealth == null` пишется `LogError`, но затем всё равно выполняется
  `_playerHealth.PlayerHealthChanged += ChangeHealthSlider` → `NullReferenceException`.
  Деление `health / _playerHealth.MaxHealth` не защищено от `MaxHealth == 0` (если в
  инспекторе выставить `_initialHealth = 0`).
- **`PlayerHealth.CheckIfDead` логирует не вовремя.** Если `_gameEndController == null`,
  ошибка пишется при каждом `TakeDamage`, ещё до проверки `_currentHealth <= 0`, после чего
  метод выходит. Здоровье не ограничивается снизу (уходит в минус); при здоровье `<= 0`
  каждый следующий удар снова вызывает `EndGame()`.
- **`GameEndController.EndGame` без защиты от повторного вызова.** Нет флага «игра уже
  завершается»: несколько вызовов (например, смерть и одновременное касание флага)
  запускают несколько корутин и `SceneManager.LoadScene`. Лог `GAME OVER!` пишется и при
  победе на финише. Во время задержки 1.5 секунды игрок продолжает управляться и может
  повторно умереть/коснуться флага.
- **`FinishFlagLogic`.** Скрипт висит на двух объектах — `FinishFlag` и `FinishFlagRod`;
  касание любого из них завершает игру. В префабе сохранено поле `_gameEndController: {fileID: 0}`,
  которого в текущем скрипте нет (устаревшие сериализованные данные). Каждый раз при
  столкновении вызывается `FindFirstObjectByType<GameEndController>()`; нет проверки, что
  игрок ещё жив; после смерти до загрузки меню можно повторно вызвать `EndGame`.
- **`Crab`/`CrabMovement`.** `SimpleHorizontalMovementBetweenPoints` не проверяет `_points`
  на `null`/пустоту и `_startPointIndex` на диапазон — при пустом массиве или неверном
  индексе будет исключение. При достижении порога `_nextPointIndex` переключается и метод
  выходит, оставляя прежнюю скорость ещё на один физический шаг; к точке краб не
  притягивается. Скорость `150 * Time.fixedDeltaTime = 3` ед/с также зависит от
  `fixedDeltaTime`; движение только по X, вертикальная скорость сохраняется.
- **`CrabShell`.** `_lastHitTime` инициализирован нулём, поэтому при касании игрока в первую
  секунду игры (`Time.time <= 1`) урон не наносится, пока время не превысит 1 с. Урон
  наносится только в `OnCollisionStay2D` с шагом 1 с; значение `_hitCooldownSeconds = 1`
  не сериализовано в префабе и берётся из значения по умолчанию. Урон не зависит от того,
  с какой стороны игрок касается оболочки.
- **`CrabLogic`.** При `_crabShell == null` в `Awake()` пишется ошибка, но краб всё равно
  уничтожается при касании игрока (проверка `_crabShell == null` в `OnCollisionEnter2D`
  проходит). Если оболочку убрать из префаба, поведение изменится на «краб умирает от
  любого касания игрока».
- **Катапульта без урона.** `Catapult` — динамическое тело с `CapsuleCollider2D`, вращаемое
  мотором `HingeJoint2D` (`-1000°/с`, `Max Motor Force = 100000`, без ограничений угла).
  Скрипта урона у неё нет: столкновение только физически отбрасывает игрока; при высокой
  угловой скорости и `Collision Detection = Discrete` возможны туннелирование и резкие
  выбросы.
- **Перекрывающиеся платформы.** `Chunk1.Land (1)` и `Chunk2.Land (1)` имеют общую левую
  границу и одинаковую верхнюю кромку (`x ≈ 72.8…99.5`, `y ≈ -4.37`): два спрайта и два
  коллайдера лежат друг в друге (лишние контакты и наложение).
- **UI и камера.** `CanvasScaler` в `Game` настроен на `800 × 600`, в `MainMenu` — на
  `1920 × 1080`; полоса здоровья маленькая (`98.55 × 39.67` px) и привязана к левому
  верхнему углу. Отдельного UI победы/поражения нет — только запись в лог и возврат в меню
  через 1.5 с. В `MainMenu` у камеры нет `UniversalAdditionalCameraData` (в `Game` он есть).
- **Камера на старте.** `Main Camera` в сцене стоит в `(26.44, 14.69, -10)` (позиция из
  редактора), а `CinemachineBrain` имеет `DefaultBlend` длительностью 2 с; при старте
  камера переезжает к игроку через `PlayerFollowCamera`. Позиция корня `Player` в префабе
  `(26.44, 12.69)` при игре не используется — `GameStarter` создаёт игрока в
  `PlayerSpawnPoint (0, 1, 0)`.
- **Мелочи.** `CrabLogic`, `CrabShell`, `PlayerMovement`, `PlayerJump`, `PlayerInput`,
  `PlayerGroundedChecker`, `GameStarter`, `PlayButton` объявлены `internal`, хотя
  используются как компоненты сцен/префабов. В `MainMenu` у `Text (TMP)` цвет текста
  тёмный `(0.196, 0.196, 0.196)` на белой стандартной кнопке; фон меню —
  однотонный `Image` `(0.842, 0.392, 0.392)`.
