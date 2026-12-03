# TECH_STACK.md — Fairy Jobmother

> ВЫСШИЙ АВТОРИТЕТ для ИИ-агента (Codex).
> При конфликте с промптом, комментарием, привычкой модели, `SKILL.md`, хуком или `DEV_RULES.md` действует этот файл.
> Если задача требует нарушить файл — остановись и спроси человека.
> Правила агента: `DEV_RULES.md`. Для людей (вёрстка, Git, процесс): `TEAM_GUIDE.md`. Точка входа: `AGENTS.md`.
> Этот файл меняют только люди, по согласию обоих разработчиков.

---

## 1. Окружение

| Параметр | Значение |
|---|---|
| Движок | **Unity 6000.6.11f1** (Unity 6.6). Версию не обновлять без решения команды |
| Шаблон проекта | Universal 2D |
| Render Pipeline | **URP, 2D Renderer** |
| Платформа | PC Standalone (Windows), 1920×1080, 16:9, чёрные полосы при другом соотношении. Scripting Backend: Mono |
| Тип игры | Чистое 2D. Cinemachine НЕ используется |
| Режим прототипа | 3 кандидата, 1 день. Всё «сколько» (дни, кандидаты, вакансии дня, награды, пороги, заряды шара) — в `SO_DemoConfig`, не в коде |
| Язык интерфейса | Только русский, локализации нет. Тексты лежат в SO и префабах |
| Active Input Handling | **Input System Package (New)** |
| Сцены | `Scene_MainMenu` (индекс 0 в Build Settings), `Scene_Gameplay` (индекс 1) |

### Структура папок и сборки
```
Assets/_Project/
  Data/              SO-типы, enum, DTO       asmdef: FairyJobmother.Data   (namespace FairyJobmother.Data)
    Cases/ Vacancies/ Config/                 ассеты SO
  Scripts/
    Core/            AppLog, GameSessionState, HRGameService, EndingCalculator,
                     SettingsService          asmdef: FairyJobmother.Core   (ссылается на Data)
    App/             GameBootstrapper, LetterboxCamera   без asmdef         (namespace FairyJobmother.App)
    UI/<Feature>/    Cabinet, Board, Computer, Toasts, Menus
                     в каждой папке *View.cs, *Presenter.cs  без asmdef     (namespace FairyJobmother.UI)
  Prefabs/UI/        префабы экранов и мелких элементов
  Settings/          GameInput.inputactions
  Art/               импортированный арт
  Tests/EditMode/    тестовая сборка (ссылается на Data, Core)
```
Одна фича = одна папка с одинаковым составом (View, Presenter). Новые файлы раскладываются по этому образцу.

### Разрешённые пакеты (всё остальное — только с разрешения человека)
- Universal RP (2D Renderer)
- Input System
- uGUI + TextMeshPro
- DOTween (бесплатная версия)
- Test Framework (EditMode-тесты логики)
- `com.unity.pipeline` — только инструмент разработки (компиляция, тесты, Console для агента); ставит человек отдельной веткой `chore/pipeline`. Проверить, что в релизной сборке (Development Build выключен) он не работает.

Версии записать после создания проекта: URP ____, Input System ____, DOTween ____, pipeline ____.

### Репозиторий (решения; процесс — `TEAM_GUIDE.md` §4)
- В Git из папок Unity — только `Assets/`, `Packages/`, `ProjectSettings/`; плюс файлы документации и конфигурации Git в корне.
- **Git LFS** (квота 10 ГБ): `*.png *.psd *.wav *.ogg *.ttf`. `.gitattributes` создаётся ДО первого коммита ассетов. Большие исходники и PSD держать в арт-репо.
- **Арт-репо отдельный**: исходные PNG без Unity-метафайлов. Роль **интегратора арта**: импорт в Unity и коммит вместе с `.meta`.
- Asset Serialization = Force Text, Visible Meta Files = включено.

---

## 2. Подсистемы

| Подсистема | Решение |
|---|---|
| UI | Только **uGUI + TextMeshPro**. UI Toolkit запрещён. Правила вёрстки: `DEV_RULES.md` §1B (агент), `TEAM_GUIDE.md` §1 (люди) |
| Камеры и Canvas | Две камеры: `Background` (чёрный фон) и главная с `LetterboxCamera` (rect 16:9). Все корневые Canvas: Screen Space – Camera, лежат в сцене. Canvas Scaler: Scale With Screen Size, 1920×1080, Match = 0.5. Префабы экранов корневых Canvas не содержат |
| Вёрстка UI | В префабах (`Assets/_Project/Prefabs/UI/`). Сцены остаются «пустыми» — `TEAM_GUIDE.md` §3 |
| Шрифты | TMP SDF Font Assets с Custom Characters — `TEAM_GUIDE.md` §2. Создают люди. Монетка: `<sprite="GoldCoin" name="UI_GoldCoin">` |
| Ввод | New Input System. `PlayerInput` (Behavior = **Invoke C# Events**) на корне префаба `PauseMenuView`. Единственный игровой action — `Pause` (Escape). UI-клики: `EventSystem` + `InputSystemUIInputModule` |
| Анимация UI | **DOTween**. Каждый твин с `.SetLink(gameObject)`. `.SetUpdate(true)` — только у твинов UI паузы и настроек. `Animator` на мелком UI не используется |
| Звук | Громкость — `AudioListener.volume`. AudioMixer в демо не используется. Прототип: заглушки (эмбиент и клик кнопки через `AudioSource`) |
| Пауза | `Time.timeScale = 0f/1f` только в `PauseMenuPresenter`. Перед выходом в меню и в `OnDestroy` вернуть 1f |
| Сцены | `SceneManager.LoadScene` по константам имён. Состояние игры между сценами не переживает |
| Серые фото | Общий спрайт-силуэт `UI_PhotoLocked` с замком. Шейдеров нет |
| Локализация | Нет (только RU) |

---

## 3. Архитектура и зависимости

- Паттерн: **MVP**. Логика и состояние — в обычных C#-классах; `View` пассивные (показывают и пробрасывают клики); `Presenter` связывает сервис и View.
- `GameSessionState` — чистые данные сессии (классы без MonoBehaviour).
- `HRGameService` — обычный C#-класс логики и событий. Получает `GameSessionState`, `SO_DemoConfig` и каталоги контента. **Не синглтон, без `Instance`.**
- `EndingCalculator` — статический класс без состояния: `FromGold(int gold, SO_DemoConfig config)`.
- `GameBootstrapper` (MonoBehaviour, `[DefaultExecutionOrder(-100)]`, `Scripts/App/`) в `Scene_Gameplay`: создаёт состояние и сервис, вызывает `Init(HRGameService)` у презентеров. Презентеры к сервису в `Awake` не обращаются.
- DI-контейнеров нет. Зависимости передаются через `Init(...)` или конструктор.
- События: `event Action<T>`. Подписка на сервис — в `Init`, отписка — в `OnDestroy`. Подписка на кнопки и View — в `OnEnable`/`OnDisable`. Всегда парно, только именованные методы.
- Синглтоны и `DontDestroyOnLoad` не используются. Исключение: статические stateless-классы `AppLog`, `SettingsService`, `EndingCalculator`.
- Новая игра = новый `GameSessionState`.
- `Core` и `Data` не зависят от UI, TMP, DOTween, `App` (контролируется asmdef).
- **Эталон (копировать структуру): ____** (заполнить после первой проверенной фичи).

---

## 4. Данные и сохранения

- Статический контент: **ScriptableObject** (`SO_Vacancy`, `SO_CandidateCase`, `SO_DemoConfig`, `SO_ReviewTemplates`). В SO — `List<T>`. `Dictionary`/`HashSet` в сериализуемых полях запрещены; в рантайме разрешены как индексы. Файлы `.asset` заполняют люди.
- SO во время игры **только читаются**.
- ID и флаги — **строки**, `snake_case`, латиница, один раз выданный ID не переименовывается. Объявляются только в SO или в классе констант `Data`.

| Что | Формат | Пример |
|---|---|---|
| Кандидат (он же ID фото) | `cand_<slug>` | `cand_faun` |
| Карточка | `card_<slug>_<источник>_<nn>` | `card_faun_cv_01`, `card_faun_stereo_01`, `card_faun_obs_01`, `card_faun_int_01`, `card_faun_orb_01` |
| Круг | `circle_<slug>_<тема>` | `circle_faun_hobby` |
| Трактовка | `opt_<slug>_<тема>_<a/b/c>` | `opt_faun_hobby_a` |
| Вопрос | `q_<slug>_<тема>` | `q_faun_master` |
| Вакансия | `vac_d<день>_<nn>` | `vac_d1_03` |

- Файлы ассетов SO без префикса `SO_`: `Case_Faun.asset`, `Vacancy_D1_03.asset`.
- Состояние сессии: примитивы, `string`, `List<>`, вложенные `[Serializable]`-классы. Без ссылок на SO и `UnityEngine.Object`: контент адресуется по ID. Поле `schemaVersion = 1`.
- Состояние меняется только методами `HRGameService`; события вызываются ПОСЛЕ изменения.
- **Сохранений игры нет** (задел под будущие — правила выше).
- `PlayerPrefs` — только настройки:
  - `Settings_MasterVolume` (float, по умолчанию 1.0) → `AudioListener.volume`
  - `Settings_IsFullscreen` (int, по умолчанию 1)
- Экономика: золото только вверх от 0. KPI 800, повышение 1400, максимум 1800. Награды и пороги — в `SO_DemoConfig`. Полные правила — `docs/PROJECT_PASSPORT.md`.

---

## 5. Стандарты C#

- **C# 9**, Nullable **выключен**. Без `record` и `init`. Pattern matching и switch-выражения разрешены.
- Именование: `PascalCase` — классы, методы, публичные члены; `_camelCase` — приватные поля; интерфейсы `IName`; enum `EName` (`ECardSource`, `EVacancyOutcome`, `ECandidateEmotion`, `EEnding`); ScriptableObject `SO_Name`; суффиксы `View`/`Presenter`.
- Namespace: `FairyJobmother.Core`, `FairyJobmother.Data`, `FairyJobmother.UI`, `FairyJobmother.App`.
- Один публичный класс — один файл, имя файла = имя класса.
- Поля для Инспектора — только `[SerializeField] private`.
- Тексты для игрока — в SO/префабах, не в коде.
- `?.` и `??` на `UnityEngine.Object` не использовать (`== null` / `!obj`).
- Нет аллокаций в `Update`: без склейки строк, `new List<>`, LINQ.

---

## 6. Логирование

- Весь вывод — через `AppLog` (`FairyJobmother.Core`). Прямой `Debug.Log/LogWarning/LogError/LogException` вне `AppLog.cs` запрещён.
- API: `Info/Warn/Error(string source, string message, [CallerMemberName] string method = "")`, `Exception(string source, Exception e, ...)`. В `source` — `nameof(Класс)`.
- Формат: `[Source] Method | Message`.
- `Info` помечен `[Conditional("UNITY_EDITOR")]` и `[Conditional("DEVELOPMENT_BUILD")]`: в релизе вызов вырезается вместе с аргументами. Аргументы `Info` без побочных эффектов.
- `Warn`, `Error`, `Exception` остаются в релизе (`Player.log`).
- Исключения не глотать: поймал — залогируй.

---

## 7. Жёсткие запреты для ИИ

**Поиск объектов и сообщения**
1. `GameObject.Find*`, `FindObjectOfType`, `FindFirstObjectByType`, `FindAnyObjectByType`, `FindObjectsByType`, `SendMessage`, `BroadcastMessage`, `SendMessageUpwards`. Ссылки — через `[SerializeField]` или `Init`. Исключение: Editor-скрипты.
2. `Camera.main` не запрещён, но не вызывать в `Update`; ссылку кэшировать или передавать через `[SerializeField]`.

**Ввод**
3. Legacy Input (`UnityEngine.Input.*`). `PlayerInput` с Behavior = Send/Broadcast Messages.

**Код и архитектура**
4. LINQ в `Update`/`LateUpdate` и частых колбэках (`onValueChanged`, drag и т.п.). В разовой загрузке допустим.
5. Синглтоны, `DontDestroyOnLoad`, изменяемое статическое состояние. Исключение: `AppLog`, `SettingsService`, `EndingCalculator`.
6. Пустой `catch`; любое молчаливое проглатывание исключений.
7. Подписка на событие без парной отписки, в том числе лямбдой.
8. `public`-поля для Инспектора.
9. `?.` / `??` на `UnityEngine.Object`.
10. `Dictionary`/`HashSet` в сериализуемых полях (SO, MonoBehaviour, состояние).
11. Изменение ScriptableObject во время игры.
12. Прямой `Debug.Log*` вне `AppLog.cs`.
13. Конкатенация строк, `new List<>()` и LINQ в `Update`.
14. `Resources.Load` и папки `Resources`.
15. Обращение к `Time.timeScale` вне `PauseMenuPresenter`.
16. Файловые сохранения игры, `BinaryFormatter`.

**UI и ассеты**
17. UI Toolkit, IMGUI. Legacy `UnityEngine.UI.Text` (только `TMP_Text`).
18. `Animator` на мелком UI. DOTween-твины без `.SetLink(gameObject)`.
19. Ручная правка YAML-файлов Unity (`.unity`, `.prefab`, `.asset`, `.meta`, `.mat`, `.anim`, `.controller`, `.inputactions`, `.asmdef`). Правки через плагин Unity: чтение проекта, компиляция, EditMode-тесты разрешены всегда. Создание и правка объектов через плагин — **только в одном префабе, путь которого назван в задаче**, по правилам `DEV_RULES.md` §1B. Сцены (`.unity`) агент не меняет никогда. `.meta`, `.asset`, `.inputactions`, `.asmdef`, `ProjectSettings/`, `Packages/` агент не меняет.
20. Добавление пакетов и ассетов, смена версии Unity — без разрешения человека.
21. Перемещение, переименование, удаление ассетов вне окна Project в Unity (для агента: вообще не делать).
22. `git commit/push/merge/checkout/reset` без явной просьбы человека.
23. `Core` и `Data` ссылаются на `UI`, TMP, DOTween, `App`.
24. Скиллы, плагины, хуки, субагенты и MCP-серверы вне белого списка `DEV_RULES.md` §6.6. Они не отменяют запреты этого файла. Из ECC разрешён **только** точечный безопасный список в `DEV_RULES.md` §6.6 (статус `proposed` в `docs/DECISIONS.md`, решение C2 — требует подтверждения обоих разработчиков); глобальные правила ECC (`common-*`, `csharp-*`) и автозапуск субагентов к проекту не применяются.