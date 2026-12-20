# Lesson 6 — Стейт-машина персонажа Ellen: движение, прыжок и анимации

Учебный проект: контроллер персонажа от третьего лица на `CharacterController` и конечном
автомате состояний. Движение, повороты, прыжок, смерть, респавн и получение урона
переключают состояния персонажа и триггеры аниматора Ellen из 3D Game Kit.

## Стек

- Unity `6000.0.26f1`
- Built-in Render Pipeline (пакеты URP/HDRP из `manifest.json` удалены; в проекте остались
  неиспользуемые URP-ассеты — см. «Известные недочёты»)
- Input System `1.11.2`, Cinemachine `3.1.2`, uGUI `2.0.0`, Visual Scripting `1.9.4`
- Платформа: Windows (отдельной сборки в ветке нет)

## Сцена

`Assets/Scenes/SampleScene.unity` — единственная сцена в Build Settings.

Сцена содержит только `Main Camera`, `Directional Light` и `Global Volume`.
Экземпляра игрока и окружения в ней нет; префаб персонажа лежит отдельно в
`Assets/Prefabs/Ellen.prefab`.

Окружение из пака лежит в `Assets/RPGPP_LT/Scene/rpgpp_lt_scene_1.0.unity`, но в Build
Settings не добавлено.

## Префаб `Ellen.prefab`

Вариант модели `Assets/3D Game Kit - Character Pack/Characters/Ellen/Models/Ellen.fbx`
(позиция в префабе `(69.2, 22.09, 46.4)`, `Animator` с контроллером
`Assets/Animations/EllenAnimations.controller`, `Apply Root Motion = false`).

Компоненты на корне:

- `CharacterController` (`height = 1.7`, `radius = 0.2`, `slopeLimit = 45`,
  `stepOffset = 0.3`, `skinWidth = 0.08`, `center = (0, 0.85, 0)`).
- `PlayerConfigComponent` — ссылка на `PlayerConfig.asset`.
- `StatesDataStorage`, `PlayerInput`, `InputObserver`, `PlayerMovementStateMachine`,
  `PlayerMovement`, `PlayerJump`, `PlayerGravityFalling`.

В префабе отсутствует `FinalMovementBrain` (см. «Известные недочёты»).

## Управление

| Действие | Action | Привязка |
|---|---|---|
| Движение и повороты | `Movement/Move` (Value, Vector2) | `W`, `S`, `A`, `D` |
| Прыжок | `Jump/Jump` | `Space` |
| Смерть | `Death/Die` | `X` |
| Респавн | `Spawn/Respawn` | `R` |
| Урон | `Hit/Hit` | ЛКМ |

Ввода камеры нет — `Main Camera` статична и не привязана к префабу.

## PlayerConfig (`ScriptableObject`)

Ассет `Assets/Scriptables/PlayerConfig.asset`, класс `Player.Config.PlayerConfig`,
компонент-обёртка `PlayerConfigComponent`.

| Поле | Значение |
|---|---|
| `RotationSpeedCoefficient` | `100` |
| `MovementSpeedCoefficient` | `10` |
| `MaxJumpVelocity` | `0.2` |
| `FallingGravityMultiplier` | `0.06` |
| `GravityY` | `-9.81` |
| `SpawnTimeSeconds` | `2.3` |
| Триггеры аниматора | `Spawn`, `Death`, `Jumping`, `TurnLeft`, `TurnRight`, `Move`, `Idle`, `Hit1`–`Hit5` |
| Имена анимаций | `DeathAnimationName = EllenDeath`, `SpawnAnimationName = EllenSpawn`, `JumpAnimationName = EllenJumpTakeOff`, `HitAnimationName = Hit`, `MovementAnimationName = Movement`, `TurnLeftAnimationName = EllenTurnLeft`, `TurnRightAnimationName = EllenTurnRight`, `IdleAnimationName = EllenIdle` |

Фактически в коде используются имена триггеров и `DeathAnimationName` / `HitAnimationName`;
остальные `*AnimationName` не читаются.

## Архитектура

### Поток состояний

- `StatesDataStorage` (в `Awake` и повторно из `PlayerMovementStateMachine.Start`) собирает
  компоненты и конфиг и создаёт по одному экземпляру каждого состояния.
- `PlayerMovementStateMachine.Start()` переводит персонажа в `Spawn`.
- `TransitionToState()` вызывает `Exit()` текущего состояния, `Enter()` нового и событие
  `StateChanged(CurrentState, _statesDataStorage)`.
- Каждое состояние в `Enter()` подписывается на `InputObserver.ChangeStateTo`, а в `Exit()`
  отписывается. `TryChangeState()` решает, принять ли запрошенный переход.
- `InputObserver` подписывается на `Die`, `Respawn`, `Jump`, `Hit`, а в `Update()` по
  `Movement/Move` запрашивает `Idle` (ноль), `TurnLeft`/`TurnRight` (только X) или `Run`.
  `ChangeState()` не шлёт событие, если запрошенное состояние совпадает с текущим.

### Состояния

| Состояние | Вход | Выход / поведение |
|---|---|---|
| `SpawnState` | Триггер `Spawn` | Через `SpawnTimeSeconds` (`2.3 с`) переходит в `Idle`; `TryChangeState` пустой |
| `IdleState` | Триггер `Idle` | Принимает любой запрошенный переход |
| `RunState` | Триггер `Move` | `PlayerMovement`: движение по `input.y * MovementSpeed` вперёд и поворот по `input.x * RotationSpeed`; при нулевом вводе — `Idle` |
| `TurnLeftState` / `TurnRightState` | Триггер `TurnLeft` / `TurnRight` | `PlayerMovement`: только поворот по `input.x * RotationSpeed`, при нулевом вводе — `Idle` |
| `JumpState` | Триггер `Jumping` | `PlayerJump`: набор вертикальной скорости `MaxJumpVelocity`, пока `_sumVelocityY < MaxJumpVelocity`; по достижении пика и приземлении — `Idle`. `TryChangeState` пустой |
| `HitState` | Случайный триггер `Hit1`–`Hit5` | Ждёт конца анимации и переходит в `Idle` |
| `DeathState` | Триггер `Death` | Переходит в `Spawn` только по запросу и после завершения клипа `EllenDeath` (`normalizedTime > 1`) |

### Компоненты движения

| Файл | Компонент | Назначение |
|---|---|---|
| `Scripts/Player/PlayerInput.cs` | `PlayerInput` | Создаёт и включает `PlayerInputActions` один раз, отключает в `OnDestroy()` |
| `Scripts/Player/PlayerConfigComponent.cs` | `PlayerConfigComponent` | Отдаёт ссылку на `PlayerConfig` |
| `Scripts/Player/Movement/StatesDataStorage.cs` | `StatesDataStorage` | Хранит `PlayerConfig`, компоненты и экземпляры состояний (`PlayerMovementStates`) |
| `Scripts/Player/Movement/InputObserver.cs` | `InputObserver` | Читает `Movement/Move`, шлёт события `Die/Spawn/Jump/Hit`, событие `ChangeStateTo` |
| `Scripts/Player/Movement/PlayerMovementStateMachine.cs` | `PlayerMovementStateMachine` | Хранит `CurrentState`, вызывает `Enter/Exit/Update`, публикует `StateChanged` |
| `Scripts/Player/Movement/PlayerMovement.cs` | `PlayerMovement` | В `RunState` и `Turn*-состояниях` кладёт движение и поворот в `FinalMovementBrain` |
| `Scripts/Player/Movement/PlayerJump.cs` | `PlayerJump` | В `JumpState` формирует подъём до `MaxJumpVelocity`, проверяет приземление |
| `Scripts/Player/Movement/PlayerGravityFalling.cs` | `PlayerGravityFalling` | Каждый `FixedUpdate` добавляет компонент гравитации с учётом `FallingGravityMultiplier` и обнуляет накопление при `velocity.y > 0` |
| `Scripts/Player/Movement/FinalMovementBrain.cs` | `FinalMovementBrain` | Очереди движения/поворота; в `FixedUpdate` суммирует движения (при прыжке отключает компонент `"Gravity"` и добавляет горизонтальную скорость с земли), вызывает `CharacterController.Move` и `transform.Rotate` |
| `Scripts/Player/Movement/MovementQueueComponent.cs` | `QueueMovementComponent` | Структура «вектор движения + источник» (`"Movement"`, `"Jump"`, `"Gravity"`) |

### Анимации и ввод

- `Assets/Animations/EllenAnimations.controller` — параметры `Move`, `Idle`, `Jumping`,
  `Spawn`, `Death`, `TurnLeft`, `TurnRight`, `Hit1`–`Hit5`; состояния и клипы Ellen из
  3D Game Kit (`EllenIdle`, `EllenRunForward`, `EllenTurnLeft/Right`, `EllenDeath`,
  `EllenSpawn`, `EllenHit*`, `Jumping`).
- `Assets/Animations/PlayerAnimations.controller` в проекте есть, но не используется.
- `Assets/Input/PlayerInputActions.inputactions` и сгенерированный `PlayerInputActions.cs`.

## Запуск

1. Открыть проект в Unity `6000.0.26f1`.
2. `Assets/Scenes/SampleScene.unity` содержит только камеру, свет и `Global Volume`.
   Чтобы проверить персонажа, добавить `Assets/Prefabs/Ellen.prefab` в сцену с полом
   (например, в окружение `Assets/RPGPP_LT/Scene/rpgpp_lt_scene_1.0.unity`, не входящее
   в Build Settings) и нажать `Play`.
3. Управление: `WASD` — движение/повороты, `Space` — прыжок, `X` — смерть, `R` — респавн,
   ЛКМ — урон.

## Структура проекта

- `Assets/Scripts/Player` — `PlayerInput.cs`, `PlayerConfigComponent.cs` и папка `Movement`
  с `FinalMovementBrain`, `InputObserver`, `PlayerGravityFalling`, `PlayerJump`,
  `PlayerMovement`, `PlayerMovementStateMachine`, `StatesDataStorage`, `MovementQueueComponent`
  и состояниями в `Movement/States`.
- `Assets/Scriptables` — `PlayerConfig.cs` и `PlayerConfig.asset`.
- `Assets/Input` — `PlayerInputActions.inputactions` и `PlayerInputActions.cs`.
- `Assets/Animations` — `EllenAnimations.controller` (используется) и `PlayerAnimations.controller`.
- `Assets/Prefabs/Ellen.prefab` — префаб персонажа.
- `Assets/Scenes/SampleScene.unity` — стартовая сцена.
- `Assets/3D Game Kit - Character Pack` — персонажи Ellen, Chomper, Grenadier, Gunner, Spitter с анимациями и материалами.
- `Assets/RPGPP_LT` — низкополигональное окружение (модели, префабы, демо-сцена).
- `Assets/Supercyan Character Pack Free Sample` — дополнительный пак персонажа и анимаций.
- `Assets/Settings` — оставшиеся URP-ассеты (`PC_RPAsset`, `Mobile_RPAsset` и др.).
- `Packages`, `ProjectSettings` — конфигурация проекта.

## Известные недочёты

- **В `SampleScene` нет персонажа и окружения.** Сцена содержит только `Main Camera`,
  `Directional Light` и `Global Volume`; `Ellen.prefab` не добавлен ни в одну сцену.
  Запуск `SampleScene` не демонстрирует контроллер — префаб нужно разместить вручную
  в сцене с полом.
- **В `Ellen.prefab` отсутствует `FinalMovementBrain`.** `StatesDataStorage` требует его
  через `[RequireComponent]`, а `PlayerComponents` получает
  `GetComponent<FinalMovementBrain>()`. В сохранённом префабе этого компонента нет:
  `PlayerFinalMovementBrain` оказывается `null`, и вызовы `AddMovementToQueue` /
  `AddRotationToQueue` из `PlayerMovement`, `PlayerJump` и `PlayerGravityFalling`
  дают `NullReferenceException`; движение и повороты не применяются.
- **Битые ссылки на URP после перехода на Built-in RP.** Пакеты URP/HDRP удалены из
  `Packages/manifest.json`, но `ProjectSettings/GraphicsSettings.asset` и
  `QualitySettings.asset` по-прежнему ссылаются на `Assets/Settings/PC_RPAsset.asset` и
  `Mobile_RPAsset.asset`, в `SampleScene` остались URP-компоненты камеры/света и ссылка на
  профиль `Global Volume`; `Assets/Settings` с URP-ассетами не удалён.
- **Порядок инициализации `InputObserver`.** Подписка на `StateChanged` происходит в
  `InputObserver.Start()`, а `PlayerMovementStateMachine.Start()` сразу переводит в `Spawn`
  и шлёт `StateChanged`. Если `StateMachine.Start()` выполнится раньше, `InputObserver`
  пропустит событие и инициализируется только на следующей смене состояния (после `Spawn`).
  Ввод в этот промежуток не работает.
- **Реентерабельный `TransitionToState` и прыжок в воздухе.** `PlayerJump.OnStateChanged`
  при `JumpState` вызывает `StartJump()`: если персонаж не на земле, тот сразу переводит
  машину в `Idle` (вложенный `StateChanged`), после чего внешний обработчик всё равно
  выполняет `_jumpAction = JumpUpdate`. В итоге `JumpUpdate` работает уже в `Idle` и
  добавляет подъём `(MaxJumpVelocity - _sumVelocityY)` в очередь движения; кроме того,
  остальные подписчики получают событие `Jump` уже после фактической смены на `Idle`.
- **`JumpState.TryChangeState` пустой.** Во время прыжка запросы `Die`, `Hit` и смены
  движения игнорируются до приземления; аналогично `SpawnState` и `DeathState` принимают
  только свои переходы.
- **Единицы гравитации.** `FinalMovementBrain` передаёт `component.Movement` напрямую в
  `CharacterController.Move` как перемещение за шаг, а `PlayerGravityFalling` кладёт туда
  `_currentGravityY`, инициализированный значением `GravityY = -9.81` и увеличиваемый на
  `GravityY * fixedDeltaTime * 0.06` без умножения на `dt`. После каждой смены состояния
  первый компонент гравитации — около `-9.8` за один `FixedUpdate`; на земле
  `_currentGravityY` продолжает накапливаться (сброс только при `velocity.y > 0`), что
  грозит провалом/телепортом при сходе с края.
- **Прыжок: смешение скорости и перемещения.** `PlayerJump` использует `MaxJumpVelocity`
  и как порог накопления `_sumVelocityY`, и как прирост движения за `FixedUpdate`
  (`(MaxJumpVelocity - _sumVelocityY) * Vector3.up` без умножения на `deltaTime`).
  При `MaxJumpVelocity = 0.2` подъём длится около секунды (50 шагов при 50 Гц) и
  складывается в несколько метров, а не в прыжок на 0.2 м/с.
- **`SpawnState` не сбрасывает таймер.** `_timeSinceSpawnStarts` увеличивается в `Update`,
  но в `Enter` не обнуляется; при повторном респавне состояние завершится на первом же
  `FixedUpdate`.
- **`HitState` ищет несуществующее состояние.** `Update` проверяет
  `IsName(_playerConfig.HitAnimationName)`, т.е. `"Hit"`, но состояния аниматора внутри
  сабстейт-машины `Hit` называются `EllenHitFront`, `EllenHitBack`, `EllenHitLeft` и т.д.
  Возврат в `Idle` по этому условию не срабатывает; фактически он зависит от
  `TryChangeState`, который проверяет только `normalizedTime >= 1` и приходящий запрос.
- **Порядок `FixedUpdate` не задан.** `PlayerMovement`, `PlayerJump`, `PlayerGravityFalling`
  добавляют элементы в очередь, а `FinalMovementBrain` применяет её в своём `FixedUpdate`.
  Без явного `Script Execution Order` возможна задержка применения на один шаг.
- **`DeathState` без проверки массива клипов.** `animatorClipInfos[0]` берётся без проверки
  длины — возможен `IndexOutOfRangeException` в первом кадре перехода.
- **Мелочи.** `StatesDataStorage` вызывает `Initialize()` дважды (`Awake` и `Start`
  машины состояний) и дважды указывает `CharacterController` в `RequireComponent`;
  `InputObserver` подписывается на Input Actions лямбдами без отписки в `OnDestroy`;
  большинство классов движения объявлены `internal`.
