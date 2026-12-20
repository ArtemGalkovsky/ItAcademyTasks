# Lesson 1 — Transform, префабы и материалы в Unity

Учебный проект: управление объектами через `Transform` и `MonoBehaviour` — движение, вращение,
масштабирование, телепортация и спавн префабов.

## Стек

- Unity `6000.0.22f1`, URP `17.0.3`, Input System `1.11.0`
- Платформа сборки: Windows x64

## Управление

- `Space` — создать случайный префаб из списка `Instantiator` (предыдущий экземпляр удаляется).

## Сцены

- `Assets/Scenes/HomeWork.unity` — основная сцена: `Directional Light`, `Main Camera`, `Instantiator`.
- `Assets/Scenes/ClassWork.unity` — классная работа: 6 экземпляров `Snowman`, `Plane`,
  `Global Volume`, камера и свет.

## Префабы и скрипты

| Префаб | Скрипт | Поведение | Значения по умолчанию |
|---|---|---|---|
| `Rotator` | `Rotator.cs` | Вращает объект: `rotationVector * speed * Time.deltaTime` | `rotationVector = (1, 2, -3)`, `speed = 10` |
| `PingPong` | `PingPong.cs` | Движется между точками через `Vector3.Lerp`, меняет направление при расстоянии меньше порога | `initialStartPosition = (10, 10, 10)`, `initialEndPosition = (0, 0, 0)`, `speed = 1`, порог `= 1` |
| `Scaler` | `Scaler.cs` | Увеличивает `localScale` через `Vector3.Lerp` до `maxScale`, затем сбрасывает в `Vector3.one` | `maxScale = (10, 10, 10)`, `scalingSpeed = 1`, порог сброса `= 1` |
| `Teleport` | `Teleport.cs` | В корутине переносит объект в случайную точку на плоскости XZ (`y = 0`) вокруг `initialPosition` | `initialPosition = (0, 0, 0)`, `xRandomRange = 10`, `zRandomRange = 10`, задержка `= 0.3 с` |
| `Instantiator` | `Instantiator.cs` | По `Space` уничтожает текущий экземпляр и создаёт случайный из `objectsToInstantiate` | список: `Rotator`, `Teleport`, `PingPong`, `Scaler` |
| `Snowman` | — | Составной префаб из 5 примитивов: `BottomSphere`, `MiddleSphere`, `TopSphere`, `LeftHand`, `RightHand` | — |

## Материалы

| Материал | Где используется | Цвет |
|---|---|---|
| `PingPong.mat` | `PingPong` (куб) | красный |
| `Scaler.mat` | `Scaler` (цилиндр) | голубой |
| `Teleport.mat` | `Teleport` (сфера, масштаб 3) | жёлто-зелёный |
| — | `Rotator` (плоскость) | материал URP по умолчанию |

## Запуск

1. Открыть проект в Unity `6000.0.22f1`.
2. Открыть `Assets/Scenes/HomeWork.unity` и нажать `Play`.
3. Либо запустить готовую сборку:
   `Built Project/HomeWork1 - PingPong, Teleport, Rotator, Scaler.exe`.

## Структура проекта

- `Assets/Scripts` — скрипты компонентов.
- `Assets/Prefabs` — префабы `Instantiator`, `PingPong`, `Rotator`, `Scaler`, `Teleport`, `Snowman`.
- `Assets/Materials` — материалы `PingPong`, `Scaler`, `Teleport`.
- `Assets/Scenes` — сцены `ClassWork`, `HomeWork`.
- `Assets/Settings` — настройки URP.
- `Built Project` — Windows-сборка `HomeWork1`.
