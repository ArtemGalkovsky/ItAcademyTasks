# Lesson 7 Upgraded — Бесконечная лестница: контейнеры, наклонные спуски и звук

Учебный проект: переработанная версия бесконечной лестницы из Lesson 7. Пять контейнеров
`StairsBoxesContainer`, внутри каждого — четыре наклонных пролёта `Staircase`, выстроенных
по спирали. `StairsGenerator` переставляет контейнеры по вертикали, когда игрок входит в
следующий `StairsBox`; красные лампы периодически гаснут и загораются снова при перестройке;
звук собран в отдельном `AudioController` с четырьмя `AudioSource`.

## Стек

- Unity `6000.0.26f1`
- URP `17.0.3` (активный конвейер: `PC_RPAsset`)
- Input System `1.11.2`, uGUI `2.0.0`, Visual Scripting `1.9.4`
- Платформа: Windows (отдельной сборки в ветке нет)

## Сцена

`Assets/Scenes/Game.unity` — единственная сцена и активная сцена в Build Settings.

Содержимое сцены:

- `Stairs` — корневой объект с 5 экземплярами `Assets/Prefabs/StairsBoxesContainer.prefab`
  и дочерним `StairsGenerator`.
- `Player` — экземпляр `Assets/Prefabs/Player.prefab` в позиции `(0, 0, 0)`, поворот `-90°` по Y.
- `MusicSource`, `PlayerStepsSource`, `BreathSource`, `ScreamSource` — отдельные объекты с `AudioSource`.
- `AudioController` — ссылки на источники звука, игрока и шансы.
- `Global Volume`.

Настройки `StairsGenerator` в сцене: 5 контейнеров, `_initialMiddleStairsBox` — первый из списка,
`_stairsContainerHeight = 25.6`. В сцене четыре контейнера стоят в `y = 0`, один — в `y = 25.6`;
`ReconstructStairs` в `Awake` расставляет остальные относительно начального.

## Префабы

### `Player.prefab`

Корень `Player` (`(0, -1.42, 0)`):

| Компонент | Параметры |
|---|---|
| `Rigidbody` | `mass = 70`, `useGravity = true`, `constraints = FreezeRotationX \| FreezeRotationZ`, `Interpolate`, `CollisionDetection = ContinuousDynamic` |
| `CapsuleCollider` | `radius = 0.5`, `height = 2`, `center = (0, 0, 0)` |
| `PlayerInput` | Создаёт и включает `PlayerInputActions`, отключает в `OnDestroy` |
| `PlayerMovement` | `_movementSpeed = 400`, `_rotationSensitivity = 1`, `_maxSlopeAngle = 45`, `_playerSlopeCheckRaycastLength = 1.3`, `_minSqrMovementToTrigger` не сериализован (дефолт `0.001`) |
| `IsGrounded` | `_raycastDistanceOnGround = 0.5`, `_raycastDistanceOnSlope = 2`, `_raycastOffsetFromPlayerCenter = (0, -0.5, 0)` |

Дочерние объекты:

- `Main Camera` (`(0, 0.63, 0.034)`) — `Camera` (`FOV = 60`, Solid Color), URP Additional Camera Data,
  `AudioListener`, собственный `PlayerInput` и `PlayerCameraVerticalRotation`
  (`_playerInput` привязан к камере, `_verticalRotationSensitivity = 1`, `_maxAngle = 90`,
  `_minAngle = -90`).
- `Mouse` — меш-указатель (масштаб `0.3`).
- `FlashLight` — меш-фонарик (масштаб `0.2`, `CapsuleCollider`) → `FlashLightLight`:
  `Light` типа Spot, цвет `(1, 0.70, 0)`, `intensity = 40`, `range = 20`,
  `spotAngle = 55.2°`.

### `StairsBoxesContainer.prefab`

Корень `StairsBoxesContainer` (`(0, 25.6, 0)` в префабе):

- `StairsBox` — триггер входа игрока.
- `BoxCollider` (`isTrigger = true`, `size = (10, 10, 5)`, `center = (0, -27, 5)`).
- `StairsRandomLightDestruction` — `_light` (дочерний `Spot Light`),
  `_randomCooldownRangeSeconds = (10, 60)`.
- `Spot Light` — `Light` типа Spot, цвет `(1, 0, 0)`, `intensity = 150`, `range = 40`.
- 4 вложенных экземпляра `Staircase.prefab` с поворотами `0°`, `90°`, `180°`, `270°` и
  смещениями, образующими замкнутый спиральный пролёт.

### `Staircase.prefab`

Один виток лестницы: `Floor` (пол `10 × 1 × 10`, слой `Ground`), `InsideWall` (`1 × 26 × 8`),
`WallNearUp`, `WallNearDown` (слой `Default`), `SlopeDown` — наклонная плоскость
(`позиция (0, -3.09, 8.51)`, масштаб `1 × 10 × 10`, слой `Ground`).

## Управление

| Действие | Action | Привязка |
|---|---|---|
| Движение | `Movement/Move` (Vector2) | `W`, `S`, `A`, `D` |
| Обзор | `Rotation/Rotate` (Vector2) | `<Pointer>/delta` |
| Прыжок | `Jump/Jump` | `Space` (действие объявлено, но кодом не используется) |

`PlayerMovement.Awake()` блокирует и скрывает курсор (`Cursor.lockState = Locked`,
`Cursor.visible = false`); действия для освобождения курсора нет.

## Механики

### `StairsGenerator` и `StairsBox`

- `StairsBox.OnTriggerEnter` проверяет `other.TryGetComponent<PlayerMovement>(out _)` и
  поднимает событие `PlayerEnterStairsBox(this)`.
- `StairsGenerator.Awake()`: если `_stairsContainers` пуст — логирует ошибку и не подписывается;
  иначе вызывает `ReconstructStairs(_initialMiddleStairsBox)` и подписывает все боксы на событие.
- `ReconstructStairs(middleStairsBox)`:
  - поднимает событие `StairsReconstructed`;
  - `stairsGoesDown = (N - 1) / 2` (для 5 контейнеров — 2);
  - сохраняет `initialStairsBoxY = middleStairsBox.position.y`, идёт по остальным контейнерам:
    первые `stairsGoesDown` опускает на `_stairsContainerHeight` каждый, следующий ставит на
    `initial + height`, остальные поднимает дальше с шагом `height`;
  - X и Z контейнеров сохраняются.
- `OnDestroy()` отписывает обработчики.

### Движение и камера

- `PlayerMovement.Update()` копит горизонтальную дельту мыши в `_mouseXDeltaSummary`.
- `PlayerMovement.FixedUpdate()`:
  - `IsOnSlope()` — луч вниз на `1.3 м`; склоном считается попадание с углом наклона
    `< _maxSlopeAngle` (45°) и не равным `0°`;
  - на склоне `Rigidbody.useGravity = false`, вне склона — `true`;
  - `Move`: `velocity = _movementSpeed * Time.fixedDeltaTime * moveDirection`
    (≈ 8 м/с); на склоне направление проецируется на плоскость (`Vector3.ProjectOnPlane`)
    и вертикальная скорость не сохраняется, вне склона `velocity.y = linearVelocity.y`;
  - `_isMoving = (transform.position - _previousPosition).sqrMagnitude > _minSqrMovementToTrigger`;
  - `Rotate`: `angularVelocity = _mouseXDeltaSummary * _rotationSensitivity * Vector3.up`,
    после чего накопление сбрасывается.
- `IsGrounded.IsPlayerGrounded()`: если `PlayerMovement.IsOnSlope()`, луч направляется вдоль
  проекции `Vector3.up` на плоскость склона (вниз, длина `2 м`), иначе вниз на `0.5 м`
  из точки `центр + (0, -0.5, 0)`.
- `PlayerCameraVerticalRotation`: вертикальный угол копится в `Update` из
  `GetMousePositionDelta().y` (`-deltaY * 1`), ограничивается `[-90°, 90°]` и применяется
  через `Quaternion.Euler(угол, 0, 0)` к локальному повороту камеры.
- `PlayerInput`: обёртка `PlayerInputActions`, `GetMousePositionDelta()` читает
  `Rotation/Rotate`.

### Свет

- В каждом контейнере свой красный `Spot Light` и `StairsRandomLightDestruction`.
- `StairsRandomLightDestruction.Awake()` запускает бесконечную корутину: каждые
  `Random.Range(10, 60)` секунд выключает `_light.enabled = false`, и подписывается на
  `StairsGenerator.StairsReconstructed`.
- При перестройке лестницы (`StairsReconstructed`) лампа снова включается
  (`_light.enabled = true`).
- `OnDestroy()` останавливает корутины и отписывается от события.

### Звук (`AudioController`)

| `AudioSource` в сцене | Клип | Настройки |
|---|---|---|
| `MusicSource` | `Assets/Sounds/Ambience_Hell_00.mp3` | `PlayOnAwake = true`, `Loop = true`, `Volume = 0.693`, `Priority = 256` |
| `PlayerStepsSource` | `Assets/Sounds/Звуки шагов в ботинках по тротуару с реагентом.wav` | `Volume = 1`, `Priority = 200`, `Loop = false` |
| `BreathSource` | `Assets/Sounds/Breath_Scared_00.mp3` | `Volume = 1`, `Priority = 128` |
| `ScreamSource` | `Assets/Sounds/Scream_Male_00.mp3` | `Volume = 1`, `Priority = 128` |

`AudioListener` находится на `Main Camera` игрока.

Поведение `AudioController` (значения сцены):

- `_breathChance = 10`, `_screamChance = 3`.
- `_randomSoundCooldownRangeSeconds = (1, 15)`; корутина ждёт
  `Random.Range(1, 15 + 1)` секунд и вызывает `PlayRandomSound()`.
- `PlayRandomSound()` берёт `Random.Range(1, 101)`:
  - `<= 10` и дыхание не играет — `BreathSource` переносится в позицию игрока и играет;
  - `<= 10 + 3` и крик не играет — `ScreamSource` переносится в
    `позиция игрока + случайное смещение в пределах ±10` по каждой оси и играет.
- В `Update()`: `MusicSource` следует за игроком; если `PlayerMovement.IsMoving()`,
  шаги не играют и `IsGrounded.IsPlayerGrounded()`, то `PlayerStepsSource` ставится
  в `позиция игрока + (0, -0.5, 0)` и запускается.

## Input Actions (`Assets/Input/PlayerInputActions.inputactions`)

| Карта | Action | Тип | Привязка |
|---|---|---|---|
| `Movement` | `Move` | Value / Vector2 | `2DVector`: `W`, `S`, `A`, `D` |
| `Rotation` | `Rotate` | Value / Vector2 | `<Pointer>/delta` |
| `Jump` | `Jump` | Button | `Space` |

`Assets/Input/PlayerInputActions.cs` — сгенерированная обёртка.

## Запуск

1. Открыть проект в Unity `6000.0.26f1`.
2. Открыть `Assets/Scenes/Game.unity` и нажать `Play`.
3. `WASD` — движение, мышь — обзор. Игрок поднимается по наклонным пролётам `SlopeDown`;
   при входе в следующий контейнер `StairsBox` лестница перестраивается, красные лампы
   гаснут по таймеру и загораются при перестройке.

## Структура проекта

- `Assets/Scripts/Audio` — `AudioController.cs`.
- `Assets/Scripts/Player` — `IsGrounded.cs`, `PlayerCameraVerticalRotation.cs`,
  `PlayerInput.cs`, `PlayerMovement.cs`.
- `Assets/Scripts/Stairs` — `StairsBox.cs`, `StairsGenerator.cs`,
  `StairsRandomLightDestruction.cs`.
- `Assets/Input` — `PlayerInputActions.inputactions`, `PlayerInputActions.cs`,
  `InputSystem_Actions.inputactions`.
- `Assets/Prefabs` — `Player.prefab`, `StairsBoxesContainer.prefab`, `Staircase.prefab`.
- `Assets/Scenes/Game.unity` + папка `Assets/Scenes/SampleScene/` с запечённым освещением.
- `Assets/Materials/Player` — `FlashLightMaterial.mat`, `PlayerBodyMaterial.mat`,
  `PlayerMouseMaterial.mat`, `PlayerPhysicalMaterial.physicMaterial`.
- `Assets/Materials/Stairs` — `FloorMaterial.mat`, `SlopeMaterial.mat`, `WallsMaterial.mat`.
- `Assets/Sounds` — 4 аудиоклипа (эмбиент, дыхание, крик, шаги).
- `Assets/Settings`, `Assets/TextMesh Pro`, `Assets/TutorialInfo` — ресурсы URP, UI и шаблона.
- `Packages`, `ProjectSettings` — конфигурация проекта.

## Известные недочёты

- **Прыжок объявлен, но не реализован.** В `PlayerInputActions` есть `Jump/Jump` на `Space`,
  но ни один скрипт не читает `Jump`; в префабе нет `PlayerJump`. Подъём возможен только
  по наклонным пролётам `SlopeDown`.
- **Нет смерти/респавна при падении.** В отличие от Lesson 7, в проекте нет `PlayerDie` или
  kill-plane: упав с лестницы, игрок падает бесконечно, перезапуск только вручную.
- **Два экземпляра `PlayerInput`.** Компонент `PlayerInput` висит и на `Player`, и на
  `Main Camera`; каждый создаёт и включает собственный `PlayerInputActions`. Горизонтальный
  поворот читает `Player`, вертикальный — камера; наборы действий продублированы.
- **Курсор не освобождается.** `PlayerMovement.Awake()` ставит `Cursor.lockState = Locked` и
  `Cursor.visible = false`, но действия/обработчика для выхода из захвата нет.
- **Лучевые проверки без маски слоёв.** `PlayerMovement.IsOnSlope()` и `IsGrounded` используют
  `Physics.Raycast` без `LayerMask`, хотя слой `Ground` (6) в проекте есть и назначен полу и
  склонам. Луч из центра игрока может задеть стену, триггер или посторонний коллайдер и дать
  ложное «на земле»/«на склоне».
- **Поведение на склоне.** При `IsOnSlope()` гравитация отключается, а при нулевом вводе
  `velocity` становится нулевой: игрок не скатывается и стоит на наклонной плоскости, пока
  не нажмёт клавиши.
- **Разная обработка осей мыши.** Горизонтальный поворот накапливается в `Update` и в
  `FixedUpdate` превращается в `angularVelocity`, вертикальный — сразу в `Update` меняет
  локальный угол камеры. Чувствительность и поведение осей зависят от частоты физики и `FixedUpdate`.
- **`AudioController` без валидации конфигурации.** При `_player == null` или отсутствии
  `IsGrounded` пишется `Debug.LogError`, но выполнение продолжается и обращается к `null`
  (`_player.GetComponent`, `_player.transform`) — `NullReferenceException`. Сумма шансов
  дыхания и крика не проверяется на `<= 100`.
- **Логика случайного звука.** Если выпало дыхание (`randomValue <= 10`), но `_breathSource`
  ещё играет, проверка дыхания пропускается, и тот же `randomValue` может пройти проверку
  крика (`<= 13`), из-за чего вместо дыхания запустится крик. Кулдаун считается как
  `Random.Range(1, 15 + 1)`, то есть верхняя граница увеличена на секунду.
- **`StairsRandomLightDestruction` без null-защиты.** При `_light == null` или
  `_stairsGenerator == null` пишется ошибка, но код продолжает выполнение
  (`_stairsGenerator.StairsReconstructed += ReEnableLight`, `_light.enabled = false` в корутине)
  — возможен `NullReferenceException`.
- **`StairsGenerator` без проверки `_initialMiddleStairsBox`.** Пустой массив обрабатывается,
  но если `_initialMiddleStairsBox` не задан или отсутствует в `_stairsContainers`,
  `ReconstructStairs` упадёт на `middleStairsBox.transform`.
- **`PlayerCameraVerticalRotation` без null-проверки `_playerInput`.** В `Awake()` сразу
  вызывается `_playerInput.Initialize()`; при незаполненной ссылке — `NullReferenceException`.
- **Мелочи.** `_minSqrMovementToTrigger` не сохранён в префабе (используется дефолт `0.001`);
  `_stairsContainers` в `StairsGenerator` не проверяется на `null`-элементы; `using System;`
  и `using UnityEngine.Serialization;` в `PlayerMovement` не используются.
