# Test 1 — Спавнер объектов с настройкой шансов

**Условие:** тестовое задание с лимитом времени — максимум 1 час 15 минут.

2D-сцена: по `Space` в прямоугольной комнате спавнится случайный объект из трёх типов
(круг, квадрат, треугольник) с учётом шансов. Шансы задаются тремя слайдерами в UI.
Объекты летают по комнате, отражаются от стен и меняют внешний вид при столкновениях:
круг — цвет, квадрат — масштаб, треугольник — форму спрайта.

## Стек

- Unity `6000.0.26f1`
- URP `17.0.3`, 2D Renderer, `com.unity.feature.2d 2.0.1`
- Input System `1.11.2`, uGUI `2.0.0`, TextMesh Pro, Visual Scripting `1.9.4`
- Единственная сцена в Build Settings: `Assets/Scenes/SampleScene.unity`

## Сцена `Assets/Scenes/SampleScene.unity`

- `Main Camera` — ортографическая, `size = 5`, фон `(0.192, 0.302, 0.475)`, тег `MainCamera`.
- `Global Light 2D` — `Light2D` типа Global, белый, `intensity = 1`.
- `EventSystem` — `InputSystemUIInputModule`.
- `Level` — пустой корневой объект.
- Четыре стены `Wall` с тегом `BouncingWall`, слоем `Default`, `BoxCollider2D` `1 × 1`:
  - левая: `(-8.88, 0.2488)`, масштаб `(1, 10.4776)`;
  - правая: `(9.11, 0.04)`, масштаб `(1, 10.4776)`;
  - верхняя: `(0.02, 5.11)`, масштаб `(19.1503, 1)`;
  - нижняя: `(0.1452, -5.09)`, масштаб `(19.1503, 1)`.
- `LeftBottom` — `(-7.89, -4.15, -0.099)`, `RightTop` — `(7.91, 3.87, -0.099)` — границы
  области спавна.
- `Spawner` — `SpawnerInput` и `Spawner`:
  - `_objectsToSpawn`: `Circle_Object1` — `33.3%`, `Square_Object2` — `33.33%`,
    `Triangle_Object3` — `33.33%`;
  - `_leftBottomEdgeOfRoomTransform` = `LeftBottom`,
    `_rightTopEdgeOfRoomTransform` = `RightTop`.
- `Canvas` — Screen Space Overlay, `CanvasScaler` (`Scale With Screen Size`,
  `1920 × 1080`, match `0`), три экземпляра `ObjectChanceSlider`:
  - `_objectIndex = 0` — `Object 3 Triangle` / `Chance` / слайдер `0…100`;
  - `_objectIndex = 1` — `Object 1 Circle`;
  - `_objectIndex = 2` — `Object 2 Square`;
  на каждом экземпляре `ObjectsChanceVisualizer` и `ChanceChanger`.

## Управление

| Действие | Карта/Action | Привязка |
|---|---|---|
| Заспавнить случайный объект | `Spawner/Spawn` (Button) | `Space` |

Шансы объектов меняются перетаскиванием трёх `Slider` в левом верхнем углу.

## Префабы

### `Assets/Prefabs/Circle_Object1.prefab`

- Слой `IgnoreCollision` (6), масштаб `0.3`, встроенный спрайт круга, белый цвет.
- `Rigidbody2D`: `Dynamic`, `mass = 1`, `gravityScale = 0`, `Constraints = Freeze Rotation`,
  `Interpolate = Interpolate`.
- `PolygonCollider2D`.
- `SimpleBounceMovement`: `_movementSpeed = 300`, `_bouncingWallTag = BouncingWall`.
- `ChangeObjectOnCollision`: `_changeColor = true`, `_changeScale = false`,
  `_changeShape = false`, `_scaleRange = (0.3, 3)`.

### `Assets/Prefabs/Square_Object2.prefab`

- Слой `IgnoreCollision`, масштаб `1`, встроенный спрайт квадрата, белый цвет.
- `Rigidbody2D`: `Dynamic`, `mass = 1`, `gravityScale = 0`, `Constraints = Freeze Rotation`,
  `Interpolate = None`.
- `PolygonCollider2D`, `SimpleBounceMovement` (`_movementSpeed = 300`,
  `_bouncingWallTag = BouncingWall`).
- `ChangeObjectOnCollision`: `_changeScale = true`, `_changeColor = false`,
  `_changeShape = false`, `_scaleRange = (0.3, 3)`.

### `Assets/Prefabs/Triangle_Object3.prefab`

- Слой `IgnoreCollision`, масштаб `1`, встроенный спрайт треугольника, белый цвет.
- `Rigidbody2D`: `Dynamic`, `mass = 1`, `gravityScale = 0`, `Constraints = Freeze Rotation`,
  `Interpolate = None`.
- `PolygonCollider2D`, `SimpleBounceMovement` (`_movementSpeed = 300`,
  `_bouncingWallTag = BouncingWall`).
- `ChangeObjectOnCollision`: `_changeShape = true`, `_changeColor = false`,
  `_changeScale = false`, `_shapeSprites` — 4 спрайта (треугольник, квадрат, круг и ещё один).

### `Assets/Prefabs/ObjectChanceSlider.prefab`

UI-шаблон строки настройки шанса: `ObjectName` (TMP), `ChanceSlider` (Slider),
`Chance` (TMP, изначально `100%`), `Background`, `Fill Area`/`Fill`, `Handle Slide Area`/`Handle`.
В самом префабе `Slider` имеет диапазон `0…1`; в сцене у трёх экземпляров диапазон
переопределён на `0…100`.

## Скрипты и механика

- `Spawner/SpawnerInput`:
  - `Initialize()` создаёт и включает `SpawnerInputActions`, подписывает
    `Spawner/Spawn` (Button, `Space`) на `SpawnRandomObject`;
  - `OnDestroy()` вызывает `Disable()`.
- `Spawner/Spawner`:
  - `ObjectSpawnConfig` — структура `{ _spawnChance, _object }` с `SetSpawnChance()`;
  - `Awake()` проверяет массив объектов и границы комнаты;
  - `SpawnRandomObject()` выбирает объект взвешенным рандомом и создаёт его в случайной
    точке между `LeftBottom` и `RightTop` с `Quaternion.identity`;
  - `GetRandomObject()` суммирует шансы, берёт `Random.Range(0f, 100f)` и возвращает первый
    объект, у которого накопленная сумма `>= randomValue`; если сумма меньше `randomValue`
    или шансов нет — возвращает `null`.
- `Objects/SimpleBounceMovement`:
  - в `Awake()` задаёт случайное направление `new Vector2(Random.Range(0f, 1f),
    Random.Range(0f, 1f)).normalized`;
  - в `FixedUpdate()` выставляет
    `linearVelocity = _movementSpeed * Time.fixedDeltaTime * _movementDirection`
    (`300 * 0.02 = 6` ед/с при 50 Гц);
  - в `OnCollisionEnter2D` при столкновении с объектом тега `_bouncingWallTag`
    отражает направление через `Vector2.Reflect(... other.contacts[0].normal).normalized`.
- `Objects/ChangeObjectOnCollision`:
  - в `Awake()` проверяет наличие спрайтов формы при `_changeShape` и берёт `SpriteRenderer`;
  - в `OnCollisionEnter2D`:
    - `_changeColor` — случайный RGB (`Random.Range(0f, 255f) / 255f` по каждому каналу);
    - `_changeScale` — `Random.Range(_scaleRange.x, _scaleRange.y) * Vector3.one`;
    - `_changeShape` — случайный спрайт из `_shapeSprites`.
- `UI/ObjectsChanceVisualizer`:
  - `Awake()` подставляет в `Slider` текущее значение шанса из `Spawner` для `_objectIndex`;
  - `OnEnable()` подписывается на `_chanceSlider.onValueChanged`, `OnDisable()` отписывается;
  - при изменении слайдера обновляет TMP-текст `newValue + "%"` и поднимает событие
    `ChanceChanged`.
- `Spawner/ChanceChanger`:
  - `Awake()` проверяет ссылки на визуализатор и спавнер;
  - `OnEnable()` подписывается на `ChanceChanged`, `OnDisable()` (в текущем коде) снова
    подписывается;
  - `ChangeValueOnSpawner(float newChance)` вызывает
    `_spawner.ObjectToSpawn[_objectIndex].SetSpawnChance(newChance)`.

## Структура проекта

- `Assets/Scripts/Objects` — `ChangeObjectOnCollision.cs`, `SimpleBounceMovement.cs`.
- `Assets/Scripts/Spawner` — `Spawner.cs`, `SpawnerInput.cs`, `ChanceChanger.cs`.
- `Assets/Scripts/UI` — `ObjectsChanceVisualizer.cs`.
- `Assets/Input` — `SpawnerInputActions.inputactions`, `SpawnerInputActions.cs`,
  `InputSystem_Actions.inputactions`.
- `Assets/Prefabs` — `Circle_Object1.prefab`, `Square_Object2.prefab`,
  `Triangle_Object3.prefab`, `ObjectChanceSlider.prefab`.
- `Assets/Scenes` — `SampleScene.unity`.
- `Assets/Settings` — настройки URP/2D Renderer.

## Запуск

1. Открыть проект в Unity `6000.0.26f1`.
2. Открыть `Assets/Scenes/SampleScene.unity` и нажать `Play`.
3. `Space` — заспавнить объект; слайдеры слева вверху меняют шансы каждого типа в процентах.

## Известные недочёты

- **`ChanceChanger.OnDisable` подписывается вместо отписки.** Вместо
  `_chanceVisualizer.ChanceChanged -= ChangeValueOnSpawner` стоит `+=`: обработчик
  накапливается при каждом включении/выключении объекта и не удаляется; после
  перезапуска/выключения могут оставаться множественные подписки и утечка. При
  `_chanceVisualizer == null` `OnEnable()` сразу падает с `NullReferenceException`, хотя
  в `Awake()` уже было записано `LogError`.
- **Сумма шансов в сцене равна 99.96%.** `33.3 + 33.33 + 33.33 = 99.96`. В оставшихся
  0.04% случаев `GetRandomObject()` возвращает `null`, `SpawnRandomObject()` пишет
  `No objects would be spawned???` и объект не появляется. Нормализации шансов и проверки
  суммы нет: при сумме больше 100% пишется `LogError`, но спавн продолжается.
- **`SetSpawnChance` не ограничивает значение.** При значении вне `[0, 100]` пишется
  `LogWarning`, но новое значение всё равно присваивается. Конструктор `ObjectSpawnConfig`
  использует `Mathf.Clamp`, а `SetSpawnChance` — нет.
- **`Spawner.Awake` падает при `null`-границах.** При `_leftBottomEdgeOfRoomTransform == null`
  или `_rightTopEdgeOfRoomTransform == null` пишется `LogError`, после чего выполняется
  `_leftBottomEdgeOfRoomTransform.position = Vector2.zero` (или аналогично для правой) —
  `NullReferenceException`. При неправильных границах (`xMin > xMax` или `yMin > yMax`)
  пишется ошибка, но спавн продолжается.
- **Нет отступов от стен при спавне.** `GetRandomPositionToSpawn()` выбирает точку в
  прямоугольнике между `LeftBottom` и `RightTop` без учёта размера объекта; объект может
  заспавниться вплотную к стене или пересечься с ней, особенно после изменения масштаба.
  `_objectsToSpawn` не проверяется на `null` перед `.Length`.
- **Начальное значение слайдера не отображается в тексте.** `ObjectsChanceVisualizer.Awake()`
  ставит `_chanceSlider.value = _spawner.ObjectToSpawn[_objectIndex].SpawnChance`, но
  подписка на `onValueChanged` происходит позже, в `OnEnable()`. Поэтому `Chance` остаётся
  `100%`, пока пользователь не подвинет слайдер, хотя реальный шанс — `33.3%`.
  `_chanceText == null` проверяется в `Awake()` только логом, а в `ChangeValue()` сразу
  используется `_chanceText.text` → `NullReferenceException`.
- **`ObjectChanceSlider.prefab` и экземпляры в сцене различаются.** В префабе у `Slider`
  `min = 0`, `max = 1`, а в трёх экземплярах сцены — `min = 0`, `max = 100`; при
  использовании префаба «как есть» значение шанса `33.3` будет ограничено единицей.
  Также в сцене у слайдеров `_objectIndex` назначены на 0/1/2, а в `Awake()` нет проверки
  индекса и длины массива `ObjectToSpawn`.
- **`ChangeObjectOnCollision` при пустом `_shapeSprites`.** Если `_changeShape = true`,
  а массив пуст, `Awake()` пишет `LogError`, но при столкновении выполняется
  `_shapeSprites[Random.Range(0, 0)]` → `IndexOutOfRangeException`.
- **Смена формы не меняет коллайдер.** `PolygonCollider2D` остаётся от исходного спрайта,
  поэтому после смены спрайта форма коллизии не соответствует форме объекта.
- **Масштаб может вырасти до 3 единиц.** `Random.Range(0.3f, 3f) * Vector3.one` равномерно
  меняет `localScale` (и коллайдер), из-за чего объект может перекрыть стены/другие объекты;
  диапазон жёстко задан в префабах.
- **`SimpleBounceMovement`.** Направление инициализируется только в первой четверти
  `(0..1, 0..1)` — все объекты стартуют вправо-вверх; при `(0, 0)` нормализация даст
  нулевой вектор и объект остановится. Скорость задаётся как
  `_movementSpeed * Time.fixedDeltaTime * _movementDirection` — зависит от
  `fixedDeltaTime`; `FixedUpdate()` каждый шаг перезаписывает `linearVelocity`, поэтому
  физические импульсы от столкновений с другими объектами не меняют направление. Отражение
  происходит только от объектов с тегом `BouncingWall` и только по `contacts[0].normal`.
- **`ChangeObjectOnCollision` срабатывает на любые столкновения**, включая столкновения
  с другими объектами (если слои/матрица коллизий это разрешают), и меняет цвет/масштаб/форму
  без кулдауна и ограничений.
- **`SpawnerInput` не освобождает Input Actions.** `OnDestroy()` только вызывает `Disable()`;
  подписка на `Spawner.Spawn.performed` не снята, `Dispose()`/`Destroy(asset)` у
  `SpawnerInputActions` не вызывается.
- **Мелочи.** Классы `SimpleBounceMovement`, `Spawner`, `SpawnerInput`,
  `ObjectsChanceVisualizer` объявлены `internal`, хотя используются как компоненты сцены.
  В `Spawner` есть `// TODO: Rename` у `ObjectSpawnConfig`. Объекты в слое
  `IgnoreCollision` (6), стены — в `Default` (0).
