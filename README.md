# Lesson 4 — Шутер-песочница: ScriptableObjects, магазины и взаимодействие

Учебный проект: небольшой 3D-шутер от первого лица. Игрок ходит, прыгает, стреляет
разными типами боеприпасов, переключает их плитами, перезаряжается и пополняет боезапас
через ящик. Оружие, магазины и боеприпасы описаны через `ScriptableObject`.

## Стек

- Unity `6000.0.23f1`, URP `17.0.3`, uGUI `2.0.0`, TextMesh Pro, Input System `1.11.1`
- Платформа: Windows (отдельной сборки в ветке нет)

## Сцена

`Assets/Scenes/Game.unity` — единственная сцена и стартовая сцена в Build Settings.

### Иерархия

- `Player` — `Rigidbody`, `CapsuleCollider`, `PlayerInput`, `PlayerMovement`, `PlayerJump`,
  `PlayerGun`, `PlayerInteract`.
  - `Main Camera` — `CameraRotation`.
  - `Cube` — визуальная модель игрока.
  - `Gun` — `GunLogic`, `GunRotation`.
    - `GunEnd` — точка спавна боеприпасов.
- `Canvas`:
  - `ScreenCenter` — прицел.
  - `GunAmmoMagazineStatus` — HUD (`MagazineStatusAndAmmoTypeVisualizer`) с текстами
    `AmmoAmount`, `KindOfAmmo`, `State`, `GunName`.
  - `InteractText` — подсказка `INTERACT (E)`.
- `Plates` — три плиты переключения боеприпасов: `DefaultBulletsPlate`, `TennisBallPlate`, `GrenadePlate`.
- `AmmoBox` — интерактивный ящик пополнения боезапаса (`AmmoBox` : `Interactable`).
- `InfoStand` — стенд с текстом управления (`InfoText`).
- `RandomObjects` — 58 кубов с `Rigidbody` для взрывов гранат.
- `Ground`, `Directional Light`, `Global Volume`, `EventSystem`.

## Управление

| Действие | Привязка Input System |
|---|---|
| Движение | `WASD` (`Movement/Move`, 2D Vector) |
| Обзор | `<Pointer>/delta` (`Movement/Look`) |
| Бег | `Shift` (`Movement/Run`) |
| Прыжок | `Space` (`Movement/Jump`) |
| Огонь | ЛКМ (`Fire/Fire`) |
| Перезарядка | `R` (`Reload/Reload`) |
| Взаимодействие | `E` (`Interact/Interact`) |
| Освободить/захватить курсор | `Esc` (`Menu/Escape`) |

## Оружие, магазины и боеприпасы

### ScriptableObjects

| Ассет | Класс | Параметры |
|---|---|---|
| `WeaponScriptableObjects/Ammo/BulletScriptable.asset` | `BulletScriptable : DefaultAmmo` | `_firingForce = 100`, `_ammoName = Bullets`, префаб `Bullet` |
| `WeaponScriptableObjects/Ammo/TennisBallScriptable.asset` | `TennisBallScriptable : DefaultAmmo` | `_firingForce = 250`, `_ammoName = Tennis Balls`, префаб `TennisBall` |
| `WeaponScriptableObjects/Ammo/GrenadeScriptable.asset` | `GrenadeScriptable : DefaultAmmo` | `_firingForce = 1500`, `_ammoName = Grenades`, префаб `Grenade`, `_explosionForce = 30`, `_explosionRadius = 8`, `_upwardsModifier = 3` |
| `WeaponScriptableObjects/Magazines/BulletsMagazine.asset` | `Magazine` | патроны `BulletScriptable`, fire rate `0.1 с`, магазин `10`, магазинов `10` |
| `WeaponScriptableObjects/Magazines/GrenadeMagazine.asset` | `Magazine` | патроны `GrenadeScriptable`, fire rate `3 с`, магазин `1`, магазинов `3` |
| `WeaponScriptableObjects/Magazines/TennisBallMagazine.asset` | `Magazine` | патроны `TennisBallScriptable`, fire rate `1 с`, магазин `3`, магазинов `3` |
| `WeaponScriptableObjects/Guns/SuperGun.asset` | `SuperGun : DefaultGun` | магазины: `BulletsMagazine`, `GrenadeMagazine`, `TennisBallMagazine` |

- У пушки в сцене `_gun = SuperGun.asset`, `_initialAmmo = BulletScriptable.asset`, `_ammoSpawnLocation = GunEnd`.
- На старте `GunLogic.Start()` вызывает `_gun.SetupGun()` и `SwapAmmoTo(_initialAmmo)` — активны патроны.
- Статус магазина (`MagazinesStates`): `HasAmmo`, `ReloadNeeded`, `ResetNeeded`,
  `GunDoesNotHaveThisMagazine`, `OnFireTime`.
- HUD показывает `A:{патроны в магазине} | M:{запасные магазины}`, тип боеприпасов, имя пушки
  (`SuperGun`) и текст статуса: `PRESS R TO RELOAD!`, `USE AMMO BOX!`, `Reloading...`.

### Префабы боеприпасов

| Префаб | Визуал | Масса | Логика |
|---|---|---|---|
| `Bullet` | капсула | `0.05` | `AmmoDefaultLogic`: удаление через `10 с` после первого столкновения |
| `TennisBall` | сфера | `0.3` | `AmmoDefaultLogic`: удаление через `10 с` после первого столкновения |
| `Grenade` | цилиндр | `2` | `GrenadeLogic`: при столкновении `Physics.OverlapSphere` (радиус `8`) и `AddExplosionForce` (`30`, `UpwardsModifier = 3`) всем `Rigidbody`; удаление сразу после столкновения |

### Компоненты

| Файл | Компонент | Поведение |
|---|---|---|
| `Scripts/Gun/GunLogic.cs` | `GunLogic` | Подписан на `Fire` и `Reload`. `Fire` проверяет магазин, fire rate и наличие патронов через `DefaultGun.Fire`, спавнит префаб в `GunEnd` и толкает его по `transform.forward * FiringForce`. При `OnFireTime` блокирует огонь на `FireRateSeconds`. Публикует `StateUpdated` для HUD. `SwapAmmoTo` ищет магазин по типу боеприпаса. `ResetMagazines` перезаряжает все магазины пушки |
| `Scripts/Gun/GunRotation.cs` | `GunRotation` | В `LateUpdate` переносит на пушку угол наклона камеры по X |
| `Scripts/Plates/Plate.cs` | `Plate` | В `OnCollisionEnter` при столкновении с игроком вызывает `GunLogic.SwapAmmoTo(_ammoToSeOnPlayer)`. `DefaultBulletsPlate` — патроны, `TennisBallPlate` — теннисные мячи, `GrenadePlate` — гранаты |
| `Scripts/Interactable/Interactable.cs` | `Interactable : IInteractable` | Базовый интерактивный объект с `UnityEvent<GameObject> Interacted` |
| `Scripts/Interactable/AmmoBox.cs` | `AmmoBox : Interactable` | По `Interact` достаёт `GunLogic` игрока и вызывает `ResetMagazines()` |
| `Scripts/Canvas/MagazineStatusAndAmmoTypeVisualizer.cs` | `MagazineStatusAndAmmoTypeVisualizer` | Подписан на `GunLogic.StateUpdated`; обновляет тексты HUD и статус по таблице `MagazineStateText[]` |
| `Scripts/Player/PlayerInput.cs` | `PlayerInput` | Лениво создаёт и включает `PlayerActions`; статический доступ к действиям и `GetRotationDelta()` |
| `Scripts/Player/PlayerMovement.cs` | `PlayerMovement` | В `FixedUpdate` задаёт `linearVelocity` от `WASD` (`_playerMovementSpeedCoefficient = 250`, бег ×`2`) и вращает игрока по горизонтали (`angularVelocity` от `delta.x * 0.8`). Управляет курсором по `Esc` |
| `Scripts/Player/CameraRotation.cs` | `CameraRotation` | Крутит камеру по вертикали (`delta.y * 0.4`), ограничивает угол `±89.9°` |
| `Scripts/Player/PlayerJump.cs` | `PlayerJump` | По `Space` проверяет землю сферой (`radius = 0.3`, `offset = 0.78`, слой земли) и применяет `AddForce(Vector3.up * 30, Impulse)` |
| `Scripts/Player/PlayerInteract.cs` | `PlayerInteract` | В `FixedUpdate` кидает луч на `3 м`; при попадании в `IInteractable` показывает `INTERACT (E)`, по `E` вызывает `Interact(gameObject)`. В качестве `_headCamera` указана камера с `CameraRotation` |
| `Scripts/Player/PlayerGun.cs` | `PlayerGun` | Хранит ссылку на объект пушки (`Gun`) |
| `Scripts/Ammo/AmmoDefaultLogic.cs` | `AmmoDefaultLogic` | Удаляет боеприпас через заданное время после столкновения |
| `Scripts/Ammo/GrenadeLogic.cs` | `GrenadeLogic : AmmoDefaultLogic` | Взрыв через `AddExplosionForce` по `Rigidbody` в радиусе |

### Сборки (`asmdef`)

- `Assets/Scriptables/Ammo/AmmoAssembly.asmdef` — боеприпасы и интерфейс `IDefaultAmmo`.
- `Assets/Scriptables/Guns/Magazines/MagazinesAssembly.asmdef` — магазины, ссылается на `AmmoAssembly`.
- `Assets/Scriptables/Guns/Guns/GunsAssembly.asmdef` — пушки, ссылается на `AmmoAssembly` и `MagazinesAssembly`.

## Запуск

1. Открыть проект в Unity `6000.0.23f1`.
2. Открыть `Assets/Scenes/Game.unity` и нажать `Play`.

## Структура проекта

- `Assets/Scripts` — игровые компоненты (`Ammo`, `Canvas`, `Gun`, `Interactable`, `Plates`, `Player`).
- `Assets/Scriptables` — определения ScriptableObject и `.asmdef`.
- `Assets/WeaponScriptableObjects` — ассеты боеприпасов, магазинов и пушки `SuperGun`.
- `Assets/Prefabs` — `Bullet`, `Grenade`, `TennisBall`.
- `Assets/Input` — `PlayerActions.inputactions` и сгенерированный `PlayerActions.cs`.
- `Assets/Scenes` — `Game.unity`.
- `Assets/Materials` — материалы оружия, плит, стенда, ящика и физические материалы.
- `Assets/TextMesh Pro`, `Assets/Settings`, `Assets/TutorialInfo` — ресурсы UI, настройки URP и файлы шаблона.
- `Packages`, `ProjectSettings` — конфигурация проекта.

## Известные недочёты

### ScriptableObjects хранят runtime-состояние

- **`DefaultMagazine`** хранит счётчики боезапаса в полях `MagazinesLeft` и
  `AmmoInCurrentMagazine`, которые меняются в `ResetMagazine()`, `ReloadMagazine()` и
  `UseAmmoIfCan()`. Это состояние лежит в самом SO-ассете, а не в локальной копии:
  все ссылки на один ассет делят один счётчик; два экземпляра `GunLogic` с одним `SuperGun.asset`
  будут расходовать общий боезапас; `AmmoBox.ResetMagazines()` сбрасывает магазины всем сразу.
  Состояние живёт в загруженном ассете, пока он в памяти (переживает перезагрузку сцены;
  в Editor — и выход из Play Mode без Domain Reload).
- **`DefaultGun`** хранит таймер стрельбы `_previousFireTime` в SO-ассете (`SetupGun()`,
  `FireIfCan()`). Несколько пушек на одном `SuperGun.asset` сбивают fire rate друг другу,
  а `Start()` второй пушки перезаписывает таймер первой.
- **UI и события** работают напрямую с SO: `GunLogic.StateUpdated` передаёт `DefaultGun` и
  `DefaultMagazine`, а `MagazineStatusAndAmmoTypeVisualizer` читает мутабельные поля магазина;
  `GunLogic.ResetMagazines()` изменяет элементы `_gun.MagazineTypes`.

  Правильнее: SO — только неизменяемый конфиг, а счётчики и таймеры — в обычных runtime-объектах,
  создаваемых на экземпляр пушки (например, `MagazineRuntime` в `GunLogic.SetupGun()`).

### Сравнение магазинов и боеприпасов по типу

- `DefaultGun.CheckIfMagazineTypeInCurrentGunMagazineTypes()` сравнивает `GetType()` магазинов.
  Все три ассета магазинов используют один класс `Magazine : DefaultMagazine`, поэтому проверка
  пропустит любой экземпляр `Magazine`, даже не входящий в `_magazineTypes`. Нужно сравнивать
  ссылки (`Contains`) или явный ID.
- `GunLogic.FindMagazineByAmmoType()` сравнивает `magazine.AmmoType.GetType() == ammo.GetType()`.
  Два разных ассета `BulletScriptable` неразличимы — всегда будет найден первый. Нужно сравнивать
  сам ассет (`magazine.AmmoType == ammo`) или ID.

### Прочие недочёты

- `MagazineStatusAndAmmoTypeVisualizer.OnDestroy()` вызывает `AddListener` вместо `RemoveListener`
  у статического `GunLogic.StateUpdated` → после перезагрузки сцены остаются мёртвые/дублирующиеся подписчики.
- `GunLogic` подписывается на статические `PlayerInput.EnabledPlayerInputActions` (`Fire`, `Reload`),
  но в `OnDestroy()` не отписывается — дубли при перезагрузке сцены.
- `GunLogic.Fire()` при состоянии `OnFireTime` вызывает `StateUpdated` дважды подряд.
- `GunLogic.Start()` обращается к `_gun.MagazineTypes.Length` без проверки `_gun != null`.
- `DefaultMagazine.ResetMagazine()` при `_magazinesNumber == 0` даёт `MagazinesLeft = -1`;
  валидации конфига нет.
- `GunLogic.SwapAmmoTo()` вызывает `FindMagazineByAmmoType()`, который уже пишет ошибку в лог,
  и логирует её повторно.
