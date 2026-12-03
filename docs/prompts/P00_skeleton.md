# P00 — Скелет кода («Fairy Jobmother»)

**Назначение:** скелет кода: типы данных, состояние, пустой каркас сервиса и точка входа в сцену. Логики и экранов здесь нет.
**Когда запускать:** после шагов 1–9 Этапа 0 (проект Unity 6000.6.11f1, Git/LFS, настройки, папки и `.asmdef`, `GameInput.inputactions`, файлы правил).
**Что дальше:** `P0.5` (`AppLog`) → `P0.7` (`LetterboxCamera`) → `P01` (логика сервиса) → `P1T` (тесты) → `P1V` (валидатор контента).
**Ветка:** `feat/skeleton`. **Режимы Codex:** план в `read-only`, код в `workspace-write` + `on-request`.
**Префабов в задаче нет.** Правила `DEV_RULES.md` §1B агенту не нужны.

---

## Что вставлять в чат

```text
Прочитай AGENTS.md, TECH_STACK.md, docs/PROJECT_PASSPORT.md, docs/ARCHITECTURE.md и разделы DEV_RULES.md §6, §7 и §8.
СНАЧАЛА ПЛАН по DEV_RULES.md §6.3. Не меняй файлы до моего «ок». Итог по §6.4 (с блоком VERIFICATION REPORT).

ЗАДАЧА: P00. Скелет кода по docs/ARCHITECTURE.md §2–§8.
Только данные, состояние и каркас. Правил игры, событий, тестов и UI в этой задаче нет.

ГДЕ РАБОТАЕШЬ
- Assets/_Project/Data (сборка FairyJobmother.Data, namespace FairyJobmother.Data).
- Assets/_Project/Scripts/Core (сборка FairyJobmother.Core, namespace FairyJobmother.Core).
- Assets/_Project/Scripts/App (без сборки, namespace FairyJobmother.App).
- Папки и .asmdef уже созданы людьми. Если их нет или ссылки между сборками не сходятся
  (Core -> Data), остановись и сообщи. Сам .asmdef не создавай и не правь.

ЧТО СОЗДАТЬ

1) Data (namespace FairyJobmother.Data)
- EEnding: Fired, ProbationFailed, Hired, EmployeeOfMonth.
- EVacancyOutcome: Ideal, Acceptable, Bad.
- DayData (сериализуемый класс): dayNumber, candidateIds, vacancyIds.
- IdealReviewData (сериализуемый класс): vacancyId, reviewText.
- SO_DemoConfig:
  - days (List<DayData>);
  - attentionPerDay, orbChargesTotal, orbFirstDay;
  - пороги концовок: probationMinGold, kpiGold, promotionGold, maxGold;
  - награды: rewardIdealClean, rewardIdealDirty, rewardAcceptable, rewardBad;
  - surveyUrl (строка, может быть пустой);
  - вычисляемое только для чтения: TotalDays = days.Count.
  Значения по умолчанию в коде не задавай. Числа вводят люди в ассете.
- SO_Vacancy: id, title, description.
- SO_CandidateCase (минимум): id, displayName, idealVacancyIds, acceptableVacancyIds,
  idealReviews (List<IdealReviewData>).
  Карточки, круги, варианты и вопросы НЕ добавляй: их структура придёт в P01.
- SO_ReviewTemplates: acceptableTemplates, badTemplates (списки строк).
- Все SO получают CreateAssetMenu в меню «FairyJobmother/...».

2) Core (namespace FairyJobmother.Core)
- PlacementRecord: candidateId, vacancyId, outcome (EVacancyOutcome), gold, reviewText, isCleanBoard.
- GameSessionState (только данные, без правил):
  schemaVersion = 1; dayIndex; candidateIndexInDay; currentCandidateId; gold;
  attentionLeft; orbChargesUsed; openedCardIds; askedQuestionIds; closedVacancyIds;
  openedPhotoCandidateIds; placementHistory (List<PlacementRecord>).
  Состояние кругов и выбранных выводов НЕ добавляй: в P01.
  Никаких ссылок на SO и UnityEngine.Object.
- HRGameService: обычный класс, не MonoBehaviour. Конструктор принимает
  (GameSessionState, SO_DemoConfig, IReadOnlyList<SO_CandidateCase>,
  IReadOnlyList<SO_Vacancy>, SO_ReviewTemplates), проверяет аргументы на null
  и бросает ArgumentNullException, сохраняет их в private readonly полях.
  Публичных методов и событий нет.

3) App (namespace FairyJobmother.App)
- GameBootstrapper (MonoBehaviour):
  - [DefaultExecutionOrder(-100)];
  - [SerializeField] private: DemoConfig, список кейсов, список вакансий, ReviewTemplates;
  - Awake создаёт GameSessionState и HRGameService из этих полей;
  - если любое поле не назначено, бросает InvalidOperationException с понятным
    текстом (AppLog ещё нет, он в P0.5);
  - после создания сервиса оставь комментарий-метку «// Init presenters here»;
  - Start не добавляй: StartNewGame появится в P01.

ЖЁСТКИЕ ОГРАНИЧЕНИЯ
- C# 9, без records и init, Nullable выключен.
- Поля для Инспектора только [SerializeField] private + публичные свойства только для чтения. Public-полей нет.
- Dictionary и HashSet в сериализуемых полях запрещены. Только List.
- ?. и ?? на UnityEngine.Object запрещены.
- Debug.Log не использовать (логирование появится в P0.5).
- Синглтонов, DontDestroyOnLoad, статического состояния нет.
- Core и Data не используют UnityEngine.UI, TMP, DOTween и не ссылаются на App.
- Не создавай .asset, .asmdef, .meta вручную, не трогай сцены, ProjectSettings, Packages, .inputactions.
  (.meta для новых .cs создаёт сам Unity, это нормально.)
- Не добавляй ничего «заодно»: никаких методов сервиса, событий, EndingCalculator, SettingsService.
- Если для поля нужны данные, которых нет в задаче (названия, числа, ID), не придумывай, спроси.

В ПЛАНЕ ПОКАЖИ
- список файлов с путями и namespace;
- поля каждого типа;
- какие скиллы вызовешь (только из белого списка DEV_RULES.md §6.6);
- что НЕ делаешь.

ПРОВЕРКА ПОСЛЕ «ОК»
- Компиляция через unity-pipeline, результат по факту в VERIFICATION REPORT.
- Детерминированный прогон запретов DEV_RULES.md §7A (см. docs/workflow/ECC_GUARDRAILS.md §1): нет public-полей, нет Debug.Log, нет ссылок Core/Data на UI/TMP/DOTween/App.
- git status: только новые .cs и их .meta.
```

---

## Проверка человеком после отчёта

- Unity компилируется, в Console нет красного.
- `git status`: только новые `.cs` и `.cs.meta` в `Data`, `Scripts/Core`, `Scripts/App`. Нет изменений в сценах, `ProjectSettings`, `Packages`, `.asmdef`.
- В `SO_DemoConfig` нет значений по умолчанию, захардкоженных в коде.
- В `GameBootstrapper` есть метка `// Init presenters here`, нет `Start`.
- Кросс-ревью второго разработчика (`TEAM_GUIDE.md` §7.2).

## Что делают люди после merge

1. Создают ассеты через меню «FairyJobmother/...»: `DemoConfig.asset`, `ReviewTemplates.asset` (в `Data/Config`), и заполняют числа: награды `300 / 200 / 150 / 0`, пороги `350 / 800 / 1400 / 1800`, Внимание `3`, шар `2`, `orbFirstDay` `2`.
2. После `P0.5` и `P0.7` кладут `GameBootstrapper` в `Scene_Gameplay` и связывают поля в микро-ветке `scene/wire-bootstrapper` (`TEAM_GUIDE.md` §3.1). До появления кандидатов и вакансий списки остаются пустыми, но с пустыми списками бутстраппер должен запускаться (проверить в Play).
