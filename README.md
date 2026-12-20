# Lesson 5 — Террейн, персонаж на CharacterController и смерть в воде

Учебный проект: прототип от третьего лица. Игрок ходит и прыгает по террейну,
при попадании в воду погибает и возрождается на точке респавна; управление — экранные
джойстики и кнопка прыжка.

## Стек

- Unity `6000.0.23f1`
- URP `17.0.3` (активный конвейер: качество `PC` → `Assets/Settings/PC_RPAsset.asset`,
  `Mobile` → `Mobile_RPAsset.asset`); в проекте также установлен пакет HDRP `17.0.3`
  и оставлены `Assets/HDRPDefaultResources`
- Input System `1.11.1`, uGUI `2.0.0`, TextMesh Pro
- Платформа: Windows (отдельной сборки в ветке нет)

## Сцена

`Assets/Scenes/Game.unity` — единственная сцена и стартовая сцена в Build Settings.

### Иерархия

- `Player` — `MeshFilter`/`MeshRenderer` (капсула), `CharacterController`
  (`height = 2`, `radius = 0.5`, `slopeLimit = 45`, `stepOffset = 0.3`, `skinWidth = 0.08`),
  `Input`, `PlayerMovement`, `PlayerWaterDie`, дочерний `BoxCollider`-триггер у ног
  (`center.y = -1.123`, размер `1 × 0.126 × 1`).
  - `Main Camera` — `Camera` (`FOV = 60`), `AudioListener` и `CameraRotation`;
    кастомный skybox из пакета `Assets/Stagit/SkyboxEarthPlanets`.
- `PlayerRespawn` — точка возрождения `(101.21, 36.12, 317.29)`.
- `Terrain` — `Terrain` + `TerrainCollider`, данные в `Assets/New Terrain.asset`;
  в проекте лежат пакеты растительности `Assets/HQP STUDIOS/...` и `Assets/TerrainSampleAssets`,
  префаб `Assets/Prefabs/Tree.prefab`. Запечённое освещение — в `Assets/Scenes/Game/`
  (`LightingData.asset`, `Lightmap-0_comp_*`, `ReflectionProbe-0.exr`).
- `Water` — куб в `(428, 5, 469)` масштаба `(1500, 1, 1500)`, материал
  `Assets/Materials/WaterMaterial.mat` (URP Lit, синий), `BoxCollider` (не триггер),
  `Rigidbody` (`isKinematic = true`, без гравитации), слой `Water` (4).
- `Canvas`:
  - `DieText` — `YOU DIED!`.
  - `JumpButton` (`Jump`) — `Button`, `OnClick` напрямую вызывает `PlayerMovement.Jump`.
  - `MovementJoyStick` (`Move Me!`) — `OnScreenStick`, `controlPath = <Gamepad>/leftStick`.
  - `CameraVerticalMovementJoyStick` (`Move ME`) — `OnScreenStick`, `controlPath = <Gamepad>/rightStick`.
- `EventSystem`, `Directional Light`, `Global Volume`.

## Управление

| Элемент | Привязка | Что делает |
|---|---|---|
| `MovementJoyStick` (левый стик) | `<Gamepad>/leftStick` → `Movement/MovementJoyStick` | Ось X — поворот игрока по горизонтали, ось Y — движение вперёд/назад (`PlayerMovement` читает только `MovementJoyStick`) |
| `CameraVerticalMovementJoyStick` (правый стик) | `<Gamepad>/rightStick` → `Rotation/RotationJoyStick` | Наклон камеры по вертикали (`CameraRotation` читает только `RotationJoyStick`) |
| `JumpButton` / `Space` | `Button.OnClick` → `PlayerMovement.Jump`; `Jump/Jump` ← `<Keyboard>/space` | Прыжок, если `CharacterController.isGrounded` |

В `PlayerInput.inputactions` также объявлены действия `Movement` (`WASD`) и `Rotation`
(`<Pointer>/delta`), но игровые скрипты их не читают (см. «Известные недочёты»).

## Скрипты

| Файл | Компонент | Поведение |
|---|---|---|
| `Assets/Scripts/Input.cs` | `Input` | Статическая обёртка над сгенерированным `PlayerInput`: `Initialize()` лениво создаёт и включает действия, `GetMouseDelta()` читает `Rotation/Rotation`. `OnDestroy()` вызывает `Disable()` |
| `Assets/Scripts/PlayerMovement.cs` | `PlayerMovement` | `CharacterController`-движение: поворот по `movement.x * 75 * dt` при `|x| > 0.3`, движение по `movement.y * 10 * dt` при `|y| > 0.3`. Вертикальная скорость: прыжок через `_isJumping`, гравитация `-9.81` с множителем падения `0.1`. Подписан на `Jump.performed` и на `PlayerWaterDie.DieEvent`; по событию смерти переносит игрока в `_respawnTransform` через `CharacterController.Move` |
| `Assets/Scripts/CameraRotation.cs` | `CameraRotation` | В `Start()` вызывает `Input.Initialize()`. В `Update()` берёт `RotationJoyStick.y`, крутит камеру на `-y * 75 * dt` и ограничивает угол `±89.9°` |
| `Assets/Scripts/PlayerWaterDie.cs` | `PlayerWaterDie` | Следит за слоем воды (`_waterLayer = Water`, бит 16). В `OnTriggerEnter` при попадании в слой воды запускает `Respawn()`: вызывает `DieEvent` (телепорт), ставит `_camera.fieldOfView = 0.01` на `1 с`, восстанавливает FOV, показывает `DieText` на `2 с`. Если `_camera` не задана, берёт `Camera.main` |

### Input Actions (`Assets/Input/PlayerInput.inputactions`)

| Карта | Action | Тип | Привязка |
|---|---|---|---|
| `Movement` | `Movement` | Value / Vector2 | `2DVector`: `W`, `S`, `A`, `D` |
| `Movement` | `MovementJoyStick` | Value / Vector2 | `<Gamepad>/leftStick` |
| `Rotation` | `Rotation` | Value | `<Pointer>/delta` |
| `Rotation` | `RotationJoyStick` | Value / Vector2 | `<Gamepad>/rightStick` |
| `Jump` | `Jump` | Button | `<Keyboard>/space` |

`PlayerInput.cs` — сгенерированная обёртка (`InputActionCodeGenerator`).

### Параметры в сцене

- `PlayerMovement`: `_movementSpeedCoefficient = 10`, `_rotationSpeedCoefficient = 75`,
  `_jumpVelocity = 0.2`, `_gravityValue = -9.81`, `_fallingGravityMultiplier = 0.1`,
  `_respawnTransform = PlayerRespawn`, зоны мёртвой зоны стиков `0.3`.
- `CameraRotation`: `_rotationVerticalSpeedCoefficient = 75`, `_maxVerticalAngle = 89.9`.
- `PlayerWaterDie`: `_waterLayer = Water`, `_dieTextVisibleTimeSeconds = 2`,
  `_cameraDisabledTimeWhenDied = 1`, `_camera = None` (используется `Camera.main`).

## Запуск

1. Открыть проект в Unity `6000.0.23f1`.
2. Открыть `Assets/Scenes/Game.unity` и нажать `Play`.
3. Управление — экранными стиками и кнопкой `Jump` (клавиатура/мышь в текущей реализации не работают).

## Структура проекта

- `Assets/Scripts` — `CameraRotation.cs`, `Input.cs`, `PlayerMovement.cs`, `PlayerWaterDie.cs`.
- `Assets/Input` — `PlayerInput.inputactions`, сгенерированный `PlayerInput.cs`, шаблонный `InputSystem_Actions.inputactions`.
- `Assets/Scenes` — `Game.unity` и папка `Game/` с запечённым освещением.
- `Assets/New Terrain.asset` — данные террейна; `Assets/Prefabs/Tree.prefab` — дерево для террейна.
- `Assets/Materials/WaterMaterial.mat` — материал воды.
- `Assets/HQP STUDIOS` — пакет Low Poly Trees and Vegetation.
- `Assets/TerrainSampleAssets` — материалы, модели и кисти для террейна.
- `Assets/Stagit/SkyboxEarthPlanets` — пакет скайбоксов.
- `Assets/Settings` — URP-ассеты, `Assets/HDRPDefaultResources` — ресурсы HDRP.
- `Assets/TextMesh Pro`, `Assets/TutorialInfo` — ресурсы UI и файлы шаблона.
- `Packages`, `ProjectSettings` — конфигурация проекта.

## Известные недочёты

- **Порядок инициализации ввода.** `Input.Initialize()` вызывается только из
  `CameraRotation.Start()`, а `PlayerMovement.Start()` сразу обращается к
  `Input.EnabledPlayerInput` (`_input.Jump.Jump.performed += ...`). Порядок `Start()`
  у компонентов на разных объектах не гарантирован: если `PlayerMovement.Start()` выполнится
  первым, будет `NullReferenceException`.
- **Некорректный `[RequireComponent]`.** В `PlayerMovement` указано
  `[RequireComponent(typeof(CharacterController), typeof(PlayerInput))]`, но `PlayerInput`
  здесь — сгенерированный класс Input Actions (не `Component` и не
  `UnityEngine.InputSystem.PlayerInput`). Требование компонента не работает как задумано;
  на сцене у `Player` висит собственный `Input`.
- **Клавиатура и мышь не работают.** `PlayerMovement` читает только `MovementJoyStick`,
  `CameraRotation` — только `RotationJoyStick`. Действия `Movement` (`WASD`) и `Rotation`
  (`<Pointer>/delta`) объявлены, а `Input.GetMouseDelta()` не используется. Строка
  `Cursor.lockState = CursorLockMode.Locked` закомментирована — курсор не блокируется.
- **Спорная физика прыжка.** В сцене `_jumpVelocity = 0.2` при `_gravityValue = -9.81` и
  `_fallingGravityMultiplier = 0.1`: при `_isJumping` скорость набирается через
  `_verticalVelocity + _jumpVelocity - _jumpVelocity * Time.deltaTime` до `_jumpVelocity`,
  а при падении гравитация умножается на `0.1`. Прыжок получается очень низким, падение —
  замедленным. Прыжок срабатывает только при `_controller.isGrounded`.
- **`PlayerWaterDie.Respawn()` и повторные срабатывания.** `StopCoroutine(Respawn())`
  передаёт новый экземпляр итератора и не останавливает уже запущенную корутину; при
  повторном входе в воду корутины могут накладываться. `OnDestroy()` не останавливает
  корутину, поэтому FOV может остаться `0.01`, если объект уничтожен во время респавна.
- **Null-проверки без выхода.** В `PlayerWaterDie.Awake()` при `_dieText == null` или
  `_camera == null` пишется `Debug.LogError`, но выполнение продолжается и обращается к
  `_camera.fieldOfView` / `_dieText.enabled` — возможен `NullReferenceException`.
- **Статическое состояние и перезагрузка сцены.** `PlayerWaterDie.DieEvent` — статический
  `UnityEvent`: `PlayerMovement.Start()` добавляет слушатель и не снимает его в `OnDestroy()`.
  `Input.EnabledPlayerInput` после `OnDestroy()` остаётся непустой ссылкой на отключённые
  действия, поэтому `Initialize()` при перезагрузке сцены не включит ввод заново;
  `PlayerMovement` также не отписывается от `Jump.performed`.
- **Проверка слоя воды.** `_waterLayer.value == (_waterLayer.value & (1 << layer))`
  при пустой маске (`Nothing`) истинна для любого слоя. В сцене маска задана (`Water`),
  но валидации на пустую маску нет.
- **Имя класса `Input`** в `Assets/Scripts/Input.cs` перекрывает `UnityEngine.Input`;
  `Input.Awake()` пустой.
- **Лишний HDRP.** В проекте одновременно установлены URP и HDRP; активный конвейер — URP
  (`PC_RPAsset`), а пакет HDRP и `Assets/HDRPDefaultResources` остаются неиспользуемыми.
