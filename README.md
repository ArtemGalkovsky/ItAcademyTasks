# Lesson 7 — Бесконечная лестница: переставляемые блоки, случайный свет и звук

Учебный проект: хоррор-прототип с бесконечной лестницей. Пять блоков-лестниц бесшовно
перестраиваются вокруг игрока, как только он входит в следующий блок; игрок автоматически
запрыгивает на ступени, в тёмных пролётах появляются и исчезают случайные источники света,
звучат шаги, дыхание, крики и эмбиент. Падение в бездну убивает игрока.

## Стек

- Unity `6000.0.26f1`
- URP `17.0.3` (активный конвейер: `PC_RPAsset` / `Mobile_RPAsset`)
- Input System `1.11.2`, uGUI `2.0.0`, Visual Scripting `1.9.4`, Test Framework `1.4.5`
- Платформа: Windows (отдельной сборки в ветке нет)

## Сцена

`Assets/Scenes/Game.unity` — единственная сцена и активная сцена в Build Settings.

Содержимое сцены:

- `StairsGenerator` — `StairsGenerator` + `RandomLightSpawner`; ссылки на 5 блоков
  `StairsBox` и на `Player`.
- 5 экземпляров префаба `Assets/Prefabs/StairsBox.prefab` (стартовые позиции в сцене:
  `(0, -28, 0)`, `(0, 28, 0)` и три в `(0, 0, 0)`; стартовым выбирается блок с индексом
  `_stairsBoxes.Length / 2`, остальные переставляются в `Awake`).
- `Player` — экземпляр `Assets/Prefabs/Player.prefab` в позиции `(-15.79, -5.38, 6.18)`.
  В сцене переопределены аудиоклипы и шансы `PlayerSound`, громкость `AudioSource = 0.395`,
  `Priority = 128` и `PlayerDie._playerMaxLinearVelocityBeforeDeath = -50`.
- `Global Volume`.

## Префаб `Player.prefab`

Иерархия: `Player` → `Main Camera`, `Flashlight` → `SpotLight`.

Компоненты корня:

| Компонент | Параметры |
|---|---|
| `Rigidbody` | `mass = 70`, `useGravity = true`, `constraints = FreezeRotationX \| FreezeRotationZ`, `Interpolate`, `CollisionDetection = Continuous` |
| `CapsuleCollider` | `radius = 0.5`, `height = 2`, `center = (0, 0, 0)` |
| `PlayerDie` | порог скорости падения: в префабе `10`, в сцене переопределён на `-50` |
| `PlayerInput` | Создаёт и включает `PlayerActions`, отключает в `OnDestroy` |
| `PlayerMovement` | `_playerMovementSpeedCoefficient = 200`, `_runSpeedMultiplier = 2`, `_rotationHorizontalSpeedCoefficient = 40` |
| `PlayerJump` | `_stairMaxHeightCanClimbMeters = 1.1`, `_autoJumpCoolDownSeconds = 0.08`, `_jumpForce = 330`, `_gravityY = -9.81`, `_maxStairsCheckDistance = 1.3`, `_groundCheckRadius = 0.3`, `_groundLayerMask = CanJumpFrom` (64, слой 6) |
| `PlayerSound` | Ссылки на клипы и шансы из сцены, `_musicTimeBetweenScreamersSeconds = 3` |
| `AudioSource` | `playOnAwake = false`, `loop` включается в `PlayerSound.Start()` |

Дочерние объекты:

- `Main Camera` — `CameraRotation` (`_rotationVerticalSpeedCoefficient = 0.4`,
  `_maxVerticalAngle = 89.9`) и URP Additional Camera Data; камера от первого лица.
- `Flashlight` — капсула-фонарик (масштаб `0.2`), внутри `SpotLight` — `Light` типа Spot:
  цвет `(0.91, 0.74, 0.19)`, `intensity = 30`, `range = 30`, `spotAngle = 30°`,
  `innerSpotAngle = 21.8°`.

## Управление

| Действие | Action | Привязка |
|---|---|---|
| Движение | `Movement/Move` (2D Vector) | `W`, `S`, `A`, `D` |
| Обзор | `Movement/Look` (Vector2) | `<Pointer>/delta` |
| Бег | `Movement/Run` | `Shift` |
| Прыжок | `Movement/Jump` | `Space` |
| Фонарик | `FlashLight/Toggle` | `<Mouse>/leftButton` (действие объявлено, но кодом не используется) |

`PlayerMovement` блокирует курсор (`Cursor.lockState = CursorLockMode.Locked`); действия для
освобождения курсора нет.

## Механики

### Бесконечная лестница

- `Assets/Prefabs/StairsBox.prefab` — прямоугольный блок 40 × 28 × 40 м: дети `Walls` и `Stairs`,
  все коллайдеры на слое `CanJumpFrom` (6), корневой `BoxCollider` — триггер
  (`size = (40, 28, 40)`, `center = (-10, 15, 0)`).
- `StairsGenerator.Awake()`:
  - проверяет массив `_stairsBoxes`, берёт высоту блока из `Collider.bounds.size.y` (28);
  - временно выключает `_player`;
  - выбирает стартовый блок `_stairsBoxes[Length / 2]` и расставляет остальные:
    `ceil(4 / 2) = 2` блока вверх с шагом 28 и 2 вниз с шагом 28 относительно Y стартового блока;
  - подписывает каждый бокс на `PlayerMovedToMe` и включает игрока.
- `StairsBox.OnTriggerEnter` шлёт событие `PlayerMovedToMe(this)`. `StairsGenerator` по нему
  вызывает `ChangeStairsPositions(новыйБлок)`: вошедший блок становится стартовым, остальные
  снова выстраиваются над и под ним, создавая ощущение бесконечной лестницы.
- В `Assets/Prefabs` также лежат префабы `StairsBox_TopBarrier` (крыша) и
  `StairsBox_WithWallAtBottom` (пол со знаком); в сцене `Game.unity` они не используются.

### Движение и прыжок

- `PlayerMovement.FixedUpdate()`:
  - `velocity = 200 * Time.fixedDeltaTime * movement` (Walk ≈ 4 м/с, с `Shift` ×2),
    вертикальная скорость сохраняется, `rigidbody.linearVelocity = velocity`;
  - поворот по горизонтали: `rotationDelta.x * 40 * Time.deltaTime` задаётся в
    `rigidbody.angularVelocity` (ограничение вращения X/Z включено в `Rigidbody`).
- `PlayerJump`:
  - ручной прыжок по `Space`: при `AmIGrounded()` (сфера радиуса 0.3 под
    `collider.bounds.min.y` по слою `CanJumpFrom`) добавляет `AddForce(Vector3.up * 330, Impulse)`;
  - авто-прыжок на ступени в `FixedUpdate`: если игрок на земле, жмёт вперёд
    (`Move.y > 0`), прошло `0.08 с` с прошлого прыжка и `IsNewStairAtFront()` —
    луч из ступней вперёд (`1.3 м`) что-то находит, а луч на высоте `1.1 м` — нет,
    вызывается `Jump()`. Флаг `_isAlreadyAtStair` не даёт прыгать непрерывно на одной ступени.
- `CameraRotation.Update()`: наклон камеры по `Look.y * -0.4`, кламп `±89.9°`.
- `PlayerDie.Update()`: если `linearVelocity.y < порога` (в сцене `-50`), пишет `GG` в лог и
  уничтожает объект игрока.

### Свет

- `RandomLightSpawner` подписывается в `Awake` на события всех `StairsBox`, запоминая коллайдер
  текущего блока.
- В бесконечном цикле ждёт `Random.Range(3, 6)` секунд (значения сцены; в префабе по умолчанию
  `15–30`) и создаёт `Assets/Prefabs/Spot Light.prefab` в случайной точке `bounds` текущего
  блока со случайным поворотом.
- `LightPrefab` в префабе `Spot Light` — `Light` (spot, белый, `intensity = 1`, `range = 10`,
  `spotAngle = 30°`) + скрипт `LightPrefab`, который уничтожает объект через
  `Random.Range(3, 10)` секунд.

### Звук (`PlayerSound`)

- Клипы в сцене:
  - `_walkAudio` — `Assets/Sounds/Звуки шагов в ботинках по тротуару с реагентом.wav`;
  - `_musicAudio` — `Assets/Horror Sfx/Mp3/Ambience_Hell_00.mp3`;
  - `_breathAudio` — `Assets/Horror Sfx/Wav/Breath Scared/Breath_Scared_00.wav`;
  - `_screamAudio` — `Assets/Horror Sfx/Wav/Scream_Male_00.wav`.
- Шансы сцены: `_breathChancePercents = 10`, `_screamChancePercents = 5`.
- При движении на земле проигрывается шаг; каждые `3 с` разыгрывается случайный звук
  (сначала шанс крика, затем дыхания), после чего возвращается эмбиент с сохранённой позиции
  `_lastMusicTime`.
- `AudioSource`: `m_Volume = 0.395`, `Priority = 128` (переопределено в сцене).

## Input Actions (`Assets/Input/PlayerActions.inputactions`)

| Карта | Action | Тип | Привязка |
|---|---|---|---|
| `Movement` | `Move` | Value | `2DVector`: `W`, `S`, `A`, `D` |
| `Movement` | `Look` | Value / Vector2 | `<Pointer>/delta` |
| `Movement` | `Run` | Button | `Shift` |
| `Movement` | `Jump` | Button | `Space` |
| `FlashLight` | `Toggle` | Button | `<Mouse>/leftButton` |

`Assets/Input/PlayerActions.cs` — сгенерированная обёртка.

## Запуск

1. Открыть проект в Unity `6000.0.26f1`.
2. Открыть `Assets/Scenes/Game.unity` и нажать `Play`.
3. `WASD` — движение, мышь — обзор, `Shift` — бег, `Space` — прыжок. Поднимаясь вперёд по
   ступеням, игрок автоматически запрыгивает на них; при падении вниз ниже порога скорости
   игрок уничтожается.

## Структура проекта

- `Assets/Scripts/Player` — `CameraRotation.cs`, `PlayerDie.cs`, `PlayerInput.cs`,
  `PlayerJump.cs`, `PlayerMovement.cs`, `PlayerSound.cs`.
- `Assets/Scripts/Level` — `LightPrefab.cs`, `RandomLightSpawner.cs`, `StairsBox.cs`,
  `StairsGenerator.cs`.
- `Assets/Input` — `PlayerActions.inputactions`, `PlayerActions.cs`, шаблонный
  `InputSystem_Actions.inputactions`.
- `Assets/Prefabs` — `Player.prefab`, `Spot Light.prefab`, `StairsBox.prefab`,
  `StairsBox_TopBarrier.prefab`, `StairsBox_WithWallAtBottom.prefab`.
- `Assets/Scenes/Game.unity` — единственная сцена.
- `Assets/Materials` — `CubesAndStairs.mat`, `Walls.mat`, `Flashlight.mat`, `Sign.mat`,
  `PlayerPhysicsMaterial.physicMaterial`.
- `Assets/Sounds` — WAV шагов.
- `Assets/Horror Sfx` — пак звуков ужасов (MP3 и WAV: эмбиент, дыхание, крики, шаги, монстры).
- `Assets/Settings`, `Assets/TextMesh Pro`, `Assets/TutorialInfo` — ресурсы URP, UI и шаблона.
- `Packages`, `ProjectSettings` — конфигурация проекта.

## Известные недочёты

- **Некорректный порог смерти в префабе `Player.prefab`.** `PlayerDie` уничтожает игрока при
  `linearVelocity.y < _playerMaxLinearVelocityBeforeDeath`. В префабе стоит `10`, поэтому при
  использовании префаба вне сцены игрок уничтожается сразу (скорость в покое `0 < 10`).
  В `Game.unity` значение переопределено на `-50`, что и спасает сцену.
- **Тумблер фонарика не реализован.** В `PlayerActions.inputactions` есть действие
  `FlashLight/Toggle` на ЛКМ, но ни один скрипт не читает `FlashLight.Toggle`; `SpotLight`
  в `Flashlight` горит постоянно.
- **Падение музыки после первого не-эмбиентного клипа.** `PlayerSound.Start()` ставит
  `_audioSource.loop = true`, но `PlayClip()` выставляет `loop = false`, а при возврате к
  `_musicAudio` цикл не восстанавливается. После первого шага/дыхания/крика эмбиент
  проигрывается один раз и останавливается навсегда.
- **`RandomLightSpawner` без начального коллайдера.** `_currentStairsBoxCollider` задаётся
  только в обработчике входа в `StairsBox`. Если к моменту первого спавна (через `3–6 с`)
  ни одно событие не сработало, `SpawnRandomLight()` обращается к `null.bounds` и бросает
  `NullReferenceException`; корутина спавна при этом прекращается.
- **`StairsBox.OnTriggerEnter` не проверяет объект.** Событие отправляется для любого
  коллайдера, вошедшего в триггер, а не только для игрока: любой другой `Rigidbody`/коллайдер
  заставит `StairsGenerator` перестроить лестницу. Кроме того, перестановка блоков вокруг
  игрока может вызывать новые `OnTriggerEnter` и повторные перестроения.
- **`StairsGenerator` без пустого массива.** При `_stairsBoxes.Length <= 0` пишется
  `Debug.LogError`, но выполнение продолжается и обращается к `_stairsBoxes[0]` —
  `NullReferenceException`/`IndexOutOfRangeException`.
- **Поворот по горизонтали зависит от частоты кадров.** `PlayerMovement` читает
  `Pointer/delta` в `FixedUpdate` и умножает на `Time.deltaTime`, задавая `angularVelocity`,
  тогда как вертикальный поворот камеры в `Update` использует дельту напрямую (без `dt`).
  Оси вращения имеют разную зависимость от FPS, а часть кадров мыши в `FixedUpdate` теряется.
- **Курсор не освобождается.** `Cursor.lockState = CursorLockMode.Locked` ставится в
  `PlayerMovement.Start()`, обработчика выхода из захвата (например, `Esc`) в действиях нет.
- **Нет респавна/UI смерти.** `PlayerDie` просто вызывает `Destroy(gameObject)` и пишет `GG`
  в лог; после падения сцена остаётся без игрока и без экрана проигрыша.
- **Мелочи.** `CameraRotation.Start()` при `_playerInput == null` пишет ошибку, но продолжает
  вызывать `_playerInput.Initialize()` (NRE); `PlayerJump` содержит неиспользуемые
  `using NUnit.Framework;`, поле `_gravityY` и `using System;`; `PlayerMovement` и `PlayerJump`
  подписываются на действия Input Actions без отписки в `OnDestroy`; у `CameraRotation` поле
  `_playerInputActions` не используется.
