# Lesson 6 Upgraded — Переработанный контроллер Ellen: состояния, анимации и Cinemachine

Учебный проект: упрощённая и переработанная версия контроллера персонажа Ellen из Lesson 6.
Вместо классов-состояний используется enum и одно событие смены состояния, движение и гравитация
идут через очереди в `LateUpdate`, анимации управляются триггерами и float-параметрами аниматора,
камера — через Cinemachine. Игрок размещён в сцене с низкополигональным окружением RPGPP_LT.

## Стек

- Unity `6000.0.26f1`
- Built-in Render Pipeline (`m_CustomRenderPipeline: {fileID: 0}`, URP/HDRP в `manifest.json` отсутствуют)
- Input System `1.11.2`, Cinemachine `3.1.2`, uGUI `2.0.0`, Visual Scripting `1.9.4`
- Платформа: Windows (отдельной сборки в ветке нет)

## Сцена и запуск

`Assets/Scenes/rpgpp_lt_scene_1.0.unity` — рабочая сцена проекта. В `EditorBuildSettings`
список сцен пуст (`m_Scenes: []`), поэтому сцену нужно открыть вручную и запускать `Play` из редактора.

Содержимое сцены:

- Окружение RPGPP_LT: группы `Vegetation`, `Props`, `Path`, `Rocks`, `Sky`, `Terrain`, `Buildings`.
- `Directional Light`.
- Экземпляр `Ellen` (префаб `Assets/Prefabs/Ellen.prefab`) в позиции `(72.95, 22.16, 35.72)`.
- `PlayerThirdPersonFollowCamera` — `CinemachineCamera` (`TrackingTarget = Ellen`, `FOV = 60`)
  с расширениями Cinemachine: Third Person Follow (`ShoulderOffset = (0.8, 1, -1)`,
  `VerticalArmLength = 1`, `CameraSide = 0.6`, `CameraDistance = 2`,
  `Damping = (0.1, 0.2, 0.3)`), деокклюдер (`AimDistance = 200`) и композер.
- `Main Camera` — `Camera` (`FOV = 60`) с `CinemachineBrain`.
- Запечённое освещение в `Assets/Scenes/rpgpp_lt_scene_1.0/`.

Управления камерой с клавиатуры/мыши нет: Cinemachine следует за `Ellen` с фиксированным смещением.

## Префаб `Ellen.prefab`

Корень `Ellen`, позиция `(72.95, 22.162693, 35.72)`, `Animator` с контроллером
`Assets/Animations/Ellen/EllenAnimator.controller`, `Apply Root Motion = false`.

| Компонент | Параметры |
|---|---|
| `CharacterController` | `height = 1.68`, `radius = 0.13`, `center = (0, 0.84, 0)`, `slopeLimit = 45`, `stepOffset = 0.3`, `skinWidth = 0.08` |
| `PlayerConfigComponent` | `_playerConfig = PlayerConfig.asset` |
| `PlayerInput` | Обёртка `PlayerInputActions`: создание и включение при `Awake`, `Disable()` в `OnDestroy` |
| `PlayerController` | Текущее состояние `PlayerCurrentState`, событие `PlayerStateChanged`, обработка ввода и анимационных событий |
| `PlayerMovement` | `_movementSpeed = 10`, `_rotationSpeed = 150` — кладёт поворот и движение в очередь `PlayerHorizontalMovementBrain` |
| `PlayerHorizontalMovementBrain` | Очередь `Queue<Vector2>`; в `LateUpdate`: `y` → движение вперёд, `x` → поворот вокруг `Vector3.up`; блокируется в состояниях `RespawningStart`, `Dead`, `Hit` |
| `PlayerJump` | `_jumpMotion = 0.03`; в состоянии `Jumping` каждый кадр добавляет остаток подъёма в `PlayerVerticalMovementBrain` |
| `PlayerGravity` | `_gravityY = -9.81`, `_fallingMultiplier = 0.2`; на земле добавляет `-0.1`, в воздухе накапливает падение |
| `PlayerVerticalMovementBrain` | Очередь `Queue<float>`; в `LateUpdate` суммирует и вызывает `CharacterController.Move(y * Vector3.up)` |
| `PlayerAnimator` | `_movementTransitionSpeed = 10`, `_hitIndexes = [0, 1, 2]`, `_rotationTransitionSpeed` не сериализован (значение по умолчанию `1`) |

## Управление

| Действие | Action | Привязка |
|---|---|---|
| Движение и повороты | `Movement/Move` (Value, Vector2) | `W`, `S`, `A`, `D` |
| Прыжок | `Jump/Jump` | `Space` |
| Удар | `Hit/Hit` | `<Pointer>/press` (ЛКМ) |
| Респавн | `Spawn/Spawn` | `R` |
| Смерть | `Death/Die` | `X` |

`Assets/Input/PlayerInputActions.inputactions` — файл действий, `PlayerInputActions.cs` — сгенерированная обёртка.

## PlayerConfig (`ScriptableObject`)

Ассет `Assets/Scriptables/PlayerConfig.asset`, класс `Player.PlayerConfig`, компонент
`PlayerConfigComponent`. В коде поля задают имена параметров аниматора:

| Поле в `PlayerConfig.cs` | Значение по умолчанию в классе |
|---|---|
| `JumpTriggerName` | `Jump` |
| `SpawnTriggerName` | `Spawn` |
| `DeathTriggerName` | `Death` |
| `HitIndexIntName` | `HitIndex` |
| `HitTriggerName` | `Hit` |
| `MovementStateFloatName` | `MovementState` |
| `RotationFloatName` | `Rotation` |
| `RotationBoolName` | `IsRotating` |

В YAML ассета сериализованы только `SpawnTriggerName = Spawn`, `DeathTriggerName = Death`,
`CanMoveBoolName = CanMove`, `HitIndexIntName = HitIndex`, `MovementStateIntName = MovementState`.
Поля `CanMoveBoolName` и `MovementStateIntName` в текущем классе отсутствуют, а остальные поля
берут значения по умолчанию из класса (см. «Известные недочёты»).

## Архитектура

### Состояния (`PlayerStates`)

`RespawningStart`, `RespawningEnd`, `Dead`, `Jumping`, `Moving`, `Idling`, `Hit`, `RotationOnSpot`.

`PlayerController` хранит `PlayerCurrentState` и публикует `PlayerStateChanged(PlayerStates, object data)`.

| Событие / ввод | Условие | Новое состояние | `data` |
|---|---|---|---|
| `Move` с ненулевым вектором | состояние `Idling`/`RespawningEnd`/`Moving`, `x != 0 && y == 0` | `RotationOnSpot` | `±1` |
| `Move` с ненулевым вектором | состояние `Idling`/`RespawningEnd`/`RotationOnSpot`, `y != 0` | `Moving` | `±1` |
| `Move` = ноль | состояние `Moving`/`RotationOnSpot` | `Idling` | `null` |
| `Space` (`JumpIfCan`) | `CharacterController.isGrounded` и состояние `Moving`/`RespawningEnd`/`Idling` | `Jumping` | `null` |
| ЛКМ (`Hit`) | состояние `Moving`/`Idling`/`RespawningEnd` | `Hit` | `null` |
| `X` (`Die`) | всегда | `Dead` | `null` |
| `R` (`SpawnPlayer`) | только из `Dead` | `RespawningStart` | `null` |
| Анимационное событие `OnSpawnEnds` | — | `RespawningEnd` | `null` |
| Анимационное событие `OnJumpEnds` | — | `Idling` | `null` |
| Анимационное событие `OnHitEnds` | — | `Idling` | `null` |

### Анимации

`Assets/Animations/Ellen/EllenAnimator.controller`:

- Параметры: триггеры `Spawn`, `Death`, `Jump`, `Hit`, `Rotate`; `int HitIndex`;
  `float MovementState`, `float Rotation`; `bool IsRotating`.
- Базовые состояния: `EllenSpawn`, `Movement` (2D blend tree по `MovementState` и `Rotation`),
  `EllenDeath`, подсостояние `Jump` (`EllenJumpTakeOff` → `EllenJumpGoesUp`/`GoesUp2` →
  `EllenJumpPeak` → `EllenJumpGoesDown2` → `EllenIdleLand` → `Movement`),
  подсостояние `Hit` (`EllenCombo1`–`EllenCombo4`, выбор по `HitIndex`), `RotationOnSpot`.
- Переходы `Any State`: `Death` → `EllenDeath`; `Hit` → `Hit`; `Jump` → `Jump`;
  `Spawn` → `EllenSpawn`. `Movement` → `Jump`/`Hit` по триггерам.
- Кастомные клипы `Assets/Animations/Ellen/*.anim` с событиями:
  - `EllenSpawn.anim` → `OnSpawnEnds`;
  - `EllenJumpPeak.anim` → `OnJumpEnds`;
  - `EllenCombo1`–`EllenCombo4.anim` → `OnHitEnds`;
  - `EllenDeath.anim`, `EllenIdleLand.anim` — без событий.

### Компоненты

| Файл | Роль |
|---|---|
| `Scripts/Player/PlayerController.cs` | Ввод, переходы состояний, обработчики анимационных событий (`OnSpawnEnds`, `OnJumpEnds`, `OnHitEnds`) |
| `Scripts/Player/PlayerMovement.cs` | В `Update` читает `Movement/Move`, нормализует и кладёт в очередь `Time.deltaTime * (x * rotationSpeed, y * movementSpeed)` |
| `Scripts/Player/PlayerHorizontalMovementBrain.cs` | В `LateUpdate` применяет очередь к `CharacterController` и `transform.Rotate` |
| `Scripts/Player/PlayerJump.cs` | В `Jumping` накапливает `_summaryJumpMotion += _jumpMotion * dt` и кладёт `_jumpMotion - _summaryJumpMotion` в вертикальную очередь; при смене состояния сбрасывает флаги |
| `Scripts/Player/PlayerGravity.cs` | При `state != Jumping` кладёт в вертикальную очередь `-0.1` на земле или накопленное падение в воздухе; при смене состояния сбрасывает накопление |
| `Scripts/Player/PlayerVerticalMovementBrain.cs` | В `LateUpdate` суммирует очередь и двигает `CharacterController` по `Vector3.up` |
| `Scripts/Player/PlayerAnimator.cs` | Плавно меняет `MovementState` и `Rotation` (`MoveTowards`), выставляет триггеры `Spawn`/`Death`/`Jump`/`Hit`, `HitIndex` и `IsRotating` |
| `Scripts/Player/PlayerInput.cs` | Создаёт и включает `PlayerInputActions`, отключает в `OnDestroy` |
| `Scripts/Player/PlayerConfigComponent.cs` | Отдаёт ссылку на `PlayerConfig`, логирует ошибку при `null` |
| `Scripts/Player/PlayerStates.cs` | Enum состояний |

## Структура проекта

- `Assets/Scripts/Player` — скрипты контроллера.
- `Assets/Scriptables` — `PlayerConfig.cs`, `PlayerConfig.asset`.
- `Assets/Input` — `PlayerInputActions.inputactions`, `PlayerInputActions.cs`, `InputSystem_Actions.inputactions`.
- `Assets/Animations/Ellen` — `EllenAnimator.controller` и кастомные клипы с событиями.
- `Assets/Prefabs/Ellen.prefab` — префаб персонажа.
- `Assets/Scenes/rpgpp_lt_scene_1.0.unity` — сцена с окружением и игроком, папка с запечённым освещением.
- `Assets/Packages/3D Game Kit - Character Pack` — персонаж Ellen, анимации, материалы.
- `Assets/Packages/RPGPP_LT` — низкополигональное окружение (модели, префабы, материалы).
- `Packages`, `ProjectSettings` — конфигурация проекта.

## Запуск

1. Открыть проект в Unity `6000.0.26f1`.
2. Открыть `Assets/Scenes/rpgpp_lt_scene_1.0.unity` (в Build Settings сцен нет).
3. Нажать `Play`. Управление: `WASD`, `Space`, ЛКМ, `R`, `X`.

## Известные недочёты

- **Стартовое состояние блокирует управление.** `PlayerStates` начинается с `RespawningStart` (0),
  и `PlayerController` не переводит игрока в `Idling`/`RespawningEnd` при старте. `Update` не
  обрабатывает ввод из `RespawningStart`, `PlayerHorizontalMovementBrain._canMoveNow` изначально
  `false`, а `PlayerAnimator` не получает события для триггера `Spawn`. В итоге сразу после запуска
  персонаж не может двигаться, прыгать и бить; работает только `X` (смерть), после чего `R`
  запускает `EllenSpawn` → `OnSpawnEnds` → `RespawningEnd`, и управление оживает.
- **Пустой Build Settings.** В `ProjectSettings/EditorBuildSettings.asset` `m_Scenes: []` —
  собрать игру с рабочей сценой нельзя, пока сцена не добавлена в билд.
- **Устаревший `PlayerConfig.asset`.** В ассете лежат поля `CanMoveBoolName` и
  `MovementStateIntName`, которых нет в `PlayerConfig.cs`, а поля `JumpTriggerName`,
  `HitTriggerName`, `MovementStateFloatName`, `RotationFloatName`, `RotationBoolName` не
  сериализованы и работают за счёт значений по умолчанию в классе. Сейчас имена совпадают с
  параметрами аниматора, но при смене дефолтов в коде ассет их не подхватит.
- **Параметр `IsRotating` и триггер `Rotate` не используются.** `PlayerAnimator` всегда
  выставляет `IsRotating = false` и никогда не ставит `true`; триггер `Rotate` не выставляется
  из кода. Состояние аниматора `RotationOnSpot` не имеет входящих переходов (на него никто не
  ссылается как на цель), поэтому недостижимо; поворот на месте фактически идёт через blend tree
  состояния `Movement` по параметру `Rotation`.
- **`HitIndex` и `EllenCombo2`.** В префабе `_hitIndexes = [0, 1, 2]`, а входы в подсостояние
  `Hit` обрабатывают только `HitIndex` 0 → `EllenCombo1`, 1 → `EllenCombo3`, 2 → `EllenCombo4`.
  `EllenCombo2` недостижим, а дефолт скрипта `{1, 2, 3, 4}` не соответствует контроллеру.
- **Смешение единиц в прыжке и зависимость от FPS.** `PlayerJump` копит
  `_summaryJumpMotion += _jumpMotion * Time.deltaTime` (при `_jumpMotion = 0.03` это ~1 с до пика),
  а в очередь кладёт `_jumpMotion - _summaryJumpMotion` как перемещение за кадр без `deltaTime`.
  Высота прыжка зависит от частоты кадров (≈0.9 м при 60 FPS, ≈0.45 м при 30 FPS, ≈1.8 м при 120 FPS).
  Конец прыжка определяется анимационным событием `OnJumpEnds` на клипе `EllenJumpPeak` (пик),
  а не проверкой земли; если событие не сработает, персонаж останется в `Jumping`.
- **Гравитация тоже в перемещении за кадр.** `PlayerGravity` копит
  `_summaryGravityY += _gravityY * Time.deltaTime * _fallingMultiplier` и кладёт `_summaryGravityY`
  в очередь без `* Time.deltaTime`. Значение клампится к `-9.81` за кадр — при долгом падении
  скорость растёт как «метры за кадр» и зависит от FPS. Любая смена состояния сбрасывает
  `_summaryGravityY` в 0, из-за чего падение на миг замедляется.
- **Два `CharacterController.Move` за кадр.** Горизонтальный и вертикальный мозги независимо
  вызывают `Move` в `LateUpdate` (порядок между ними не задан); `isGrounded` проверяется в
  `Update` до этих перемещений.
- **Порядок `Update` не задан.** `PlayerController`, `PlayerMovement`, `PlayerJump`, `PlayerGravity`
  и `PlayerAnimator` читают/меняют состояние в `Update` без явного `Script Execution Order`;
  `PlayerJump.UpdateJumpMotion` вызывается и из `OnStateChanged`, и из `Update` — в первом кадре
  прыжка возможен двойной шаг.
- **Повторная смерть.** Обработчик `Death.Die` не проверяет `PlayerCurrentState` и всегда шлёт
  `Dead`; повторное нажатие `X` в состоянии `Dead` заново запускает триггер и анимацию смерти.
- **Ограничения состояний.** `Hit` и `Jump` недоступны из `RotationOnSpot`, а `Hit` — из `Jumping`;
  `SpawnPlayer()` из `Dead` запускает спавн без ожидания конца анимации смерти.
- **Подписки без отписки.** `PlayerController` подписывается на `PlayerInputActions` в `Awake`
  и не отписывается в `OnDestroy`; `PlayerAnimator`, `PlayerJump`, `PlayerGravity`,
  `PlayerHorizontalMovementBrain` не отписываются от `PlayerStateChanged` (уничтожаются вместе с
  объектом, но при перезагрузке сцены возможны утечки/дубли).
- **Ротация анимации после выхода из поворота.** `PlayerAnimator.OnStateUpdated` выставляет
  аниматору `Rotation = 0`, но `_currentRotationValue` не сбрасывает; следующий `Update`
  перезаписывает параметр значением `MoveTowards(current, 0, 1 * dt)` — параметр на кадр
  возвращается почти к прежнему значению и затухает до секунды (`_rotationTransitionSpeed`
  в префабе не сохранён, берётся дефолт `1`).
