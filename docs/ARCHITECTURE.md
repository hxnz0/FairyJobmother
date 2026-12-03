

    Для кого: для ИИ-агента. Здесь описано, из каких частей состоит код, кто за что отвечает и в какую сторону разрешены зависимости. Кода здесь нет.
    Приоритет: TECH_STACK.md > DEV_RULES.md > AGENTS.md > этот файл. Если файл расходится с TECH_STACK.md, прав TECH_STACK.md. Не исправляй документы сам, сообщи о расхождении.
    Статус: контракт для Промпта 1 (P01). Точные сигнатуры методов и события фиксируются в P01 и в коде. После ворот G1 публичный API сервиса заморожен, менять его можно только по решению людей с записью в docs/DECISIONS.md.
    Если чего-то не хватает (поле, событие, ID, префаб), спроси. Не додумывай и не расширяй архитектуру «заодно».

1. Принципы

    MVP. Данные и логика лежат в Core/Data и ничего не знают про UI. View только показывает и ловит клики. Presenter связывает View с сервисом.
    Состояние отдельно от логики. GameSessionState содержит только данные. HRGameService содержит правила игры и работает с состоянием.
    Нет синглтонов, DontDestroyOnLoad и статического состояния. Исключения только AppLog, SettingsService, EndingCalculator (TECH_STACK.md §7, запрет №5).
    Контент в ScriptableObject. В игре SO не меняются. Ссылки между SO только по строковым ID.
    Все «сколько» из SO_DemoConfig. В коде нет захардкоженных чисел дней, кандидатов, Внимания, зарядов шара, порогов и наград.
    Сервис не создаёт UI и не знает про Unity-объекты сцены. Он общается с внешним миром только событиями и возвращаемыми значениями.
    Готовность к сохранениям. Состояние сериализуемо по смыслу (schemaVersion = 1, нет ссылок на UnityEngine.Object). Сами сохранения не реализуются.

2. Сборки (asmdef) и направление зависимостей
Сборка	Папка	Содержит	Может ссылаться на
FairyJobmother.Data	Assets/_Project/Data	SO_*, DayData, IdealReviewData, EVacancyOutcome, EEnding	только Unity (без UI, TMP, DOTween)
FairyJobmother.Core	Assets/_Project/Scripts/Core	AppLog, GameSessionState, HRGameService, EndingCalculator, SettingsService	Data
Без asmdef (Assembly-CSharp)	Scripts/App, Scripts/UI	GameBootstrapper, LetterboxCamera, все *View, *Presenter	Core, Data, TMP, DOTween, Input System
Тестовая	Tests/EditMode	EditMode-тесты	Core, Data

Направление зависимостей: UI → Core → Data. Обратно нельзя: Core и Data не используют UnityEngine.UI, TMP, DOTween, App (запрет №23). Data не ссылается на Core.

Namespaces: FairyJobmother.Data, FairyJobmother.Core, FairyJobmother.UI, FairyJobmother.App.
3. Структура папок

text

Assets/_Project/
  Data/                      (asmdef FairyJobmother.Data)
    Cases/                   Case_Faun.asset ...
    Vacancies/               Vacancy_D1_01.asset ...
    Config/                  DemoConfig.asset, ReviewTemplates.asset
  Scripts/
    Core/                    (asmdef FairyJobmother.Core)
    App/                     GameBootstrapper, LetterboxCamera
    UI/<Feature>/            *View.cs, *Presenter.cs
  Prefabs/UI/
  Settings/GameInput.inputactions
  Art/                       (спрайты PH_..., шрифты, TMP Sprite Asset GoldCoin)
  Tests/EditMode/

Файлы SO именуются без префикса SO_. Имя файла не равно ID, ID лежит внутри ассета.
4. Данные (ScriptableObject)

Ссылки между ассетами только по ID. Конвенция ID в TECH_STACK.md (cand_*, card_*, circle_*, opt_*, q_*, vac_d<день>_<nn>).
Тип	Поля (смысл)
SO_DemoConfig	days: List<DayData>; attentionPerDay (3); orbChargesTotal (2); orbFirstDay (2); пороги (800 / 1400 / 1800); награды (300 / 200 / 150 / 0); surveyUrl (строка, может быть пустой). Вычисляемо: totalDays = days.Count; число фото = число кандидатов
DayData	dayNumber; candidateIds; vacancyIds
SO_CandidateCase	id; idealVacancyIds; acceptableVacancyIds; List<IdealReviewData>; карточки, круги, варианты выводов, вопросы интервью (структура уточняется в P01)
IdealReviewData	vacancyId; reviewText
SO_Vacancy	id; название, описание (для списка вакансий)
SO_ReviewTemplates	acceptableTemplates; badTemplates; подстановки {candidate}, {vacancy}

Правила данных:

    Не использовать Dictionary/HashSet в сериализуемых полях. Используй List, словари строй в рантайме внутри сервиса.
    Любой ID из кейса должен существовать в банке (проверяет валидатор P1V).
    Любой не-Ideal и не-Acceptable результат для кандидата считается Bad. Отдельного списка Bad нет.
    surveyUrl добавляется в SO_DemoConfig в P01 вместе с остальными полями. Пустая строка означает «кнопки опросника нет».

5. Состояние: GameSessionState

Только данные, без методов с правилами, без ссылок на SO и Unity-объекты. Идентификация сущностей по ID.
Группа	Что хранится
Служебное	schemaVersion = 1
Прогресс	индекс дня, индекс кандидата в дне, ID текущего кандидата
Экономика	золото (≥0, только растёт)
Ресурсы	оставшееся Внимание текущего дня, использованные заряды шара
Кандидат	ID открытых карточек, ID заданных вопросов, состояние кругов (по ID), выбранные выводы (ID вариантов)
Вакансии	ID закрытых вакансий (общий банк)
История	список подборов: кандидат, вакансия, класс результата (Ideal/Acceptable/Bad), золото, текст отзыва, признак «чистая доска»
Фото	ID кандидатов, чьи фото открыты

Состояние создаёт GameBootstrapper. Новая игра = новый экземпляр состояния. Ничего не живёт между сценами.
6. Логика: HRGameService

Обычный C#-класс. Создаётся в GameBootstrapper.Awake. Конструктор принимает: GameSessionState, SO_DemoConfig, IReadOnlyList<SO_CandidateCase>, IReadOnlyList<SO_Vacancy>, SO_ReviewTemplates. Не наследует MonoBehaviour, не обращается к UnityEngine.UI, Time, сценам, Resources.
6.1. Публичные методы (контракт)
Метод	Что делает
StartNewGame	Сбрасывает прогресс на начало, готовит первый день и первого кандидата
LoadCandidate	Делает текущим следующего кандидата дня, выдаёт карточки по CV
GrantCard	Открывает карточку по ID (один раз, повтор игнорируется) и при необходимости формирует тост
AskInterviewQuestion	Задаёт вопрос по ID (один раз), открывает связанные карточки
SelectCircleConclusion	Записывает выбранный вывод для круга
UnpackCircle	Раскрывает круг, когда карточек достаточно
VerifyConclusionsWithAttention	Проверяет выводы, тратит Внимание, возвращает результат по кругам
CheckBoardPurity	Определяет «чистую доску» (все выводы верны)
UseMagicOrb	Использует заряд шара, если доступен по дню и остатку, открывает карточку
AssignCandidateToVacancy	Назначает кандидата на вакансию: определяет класс (Ideal/Acceptable/Bad), начисляет золото, закрывает вакансию, формирует отзыв, открывает фото при Ideal + чистая доска
ProceedAfterReport	Закрывает отчёт и выполняет переход по nextActionType
6.2. События
Событие	Когда
OnCandidateInitialized	Загружен текущий кандидат
OnCardDiscovered	Открыта новая карточка
OnCircleStateChanged	Изменилось состояние круга или выбранный вывод
OnConclusionsVerified	Результат проверки выводов
OnEconomyChanged	Изменилось золото, Внимание или заряды шара
OnEmotionChanged	Изменилась эмоция кандидата
OnEmploymentReportReady	Подбор завершён, готов отчёт (в данных события есть nextActionType)
OnPlacementHistoryUpdated	Обновилась история подборов или Фотоархив
OnToastNotification	Нужно показать тост (с готовым текстом)
OnDemoFinished	Закрыт последний отчёт последнего дня

Правила событий:

    События вызываются после изменения состояния. Подписчик видит уже новое состояние.
    Сервис не знает, кто подписан. Подписчиков может не быть.
    Событие не несёт ссылок на View или Unity-объекты.

6.3. nextActionType
Значение	Ситуация	Что делает ProceedAfterReport
0	Есть следующий кандидат в этот день	Вызывает загрузку следующего кандидата
1	Конец дня, не последнего	Переходит к следующему дню (сброс Внимания, новый список кандидатов)
2	Конец последнего дня	Вызывает OnDemoFinished

Для P01 уточнить и записать в docs/DECISIONS.md: какие данные несёт OnDemoFinished. Для логирования достаточно итогового золота и EEnding. UI конца демо эти данные не показывает.
6.4. Правила расчёта

    Класс результата: вакансия из idealVacancyIds → Ideal; из acceptableVacancyIds → Acceptable; иначе Bad.
    Золото: Ideal + чистая доска = награда 300; Ideal без чистой доски = 200; Acceptable = 150; Bad = 0. Значения из SO_DemoConfig.
    Закрытая вакансия: повторное назначение на неё запрещено, сервис отклоняет вызов и пишет в AppLog.
    Внимание: проверка при нулевом остатке не выполняется и не уходит в минус.
    Шар: недоступен до orbFirstDay, не больше orbChargesTotal за игру.
    Отзыв: Ideal берёт reviewText из IdealReviewData по vacancyId; Acceptable/Bad берут шаблон из SO_ReviewTemplates с подстановкой {candidate}, {vacancy}. Выбор шаблона детерминированный (хэш от стабильных данных, не Random, не string.GetHashCode, который в .NET нестабилен между запусками, нужен собственный простой хэш).
    Ошибочные вызовы (неизвестный ID, повторное действие) сервис игнорирует без исключения и пишет AppLog.Warn. Исключения только для нарушенных инвариантов конструктора.

6.5. Тосты

Тексты фиксированы:

    «Добавлены новые карточки на основе CV»;
    «Добавлена новая карточка на основе интервью»;
    «Добавлена новая карточка: внешность и поведение»;
    «Добавлена новая карточка: магический шар».

Сервис формирует событие OnToastNotification, показывает его только ToastPresenter.
7. Вспомогательные классы Core
Класс	Роль
AppLog	Единственное место с Debug.Log*. Info/Warn/Error(source, message), Exception(source, ex). Info вырезается вне редактора и Development Build
EndingCalculator	Статичный, без состояния. Преобразует золото и SO_DemoConfig в EEnding. Границы тестируются: 300 / 350 / 750 / 800 / 1350 / 1400 / 1800
SettingsService	Статичный. Громкость и полноэкранный режим, чтение/запись через PlayerPrefs. Не зависит от HRGameService

EEnding: Fired, ProbationFailed, Hired, EmployeeOfMonth. Лежит в Data.
8. Сцены и инициализация
8.1. Scene_MainMenu (индекс 0)

Камеры, EventSystem, Canvas с MainMenuView и SettingsModalView. Нет GameBootstrapper и PlayerInput. Меню и настройки не зависят от HRGameService.
8.2. Scene_Gameplay (индекс 1)

Камеры, EventSystem с InputSystemUIInputModule, GameBootstrapper, корневые Canvas с префабами экранов.
8.3. Порядок запуска

    GameBootstrapper ([DefaultExecutionOrder(-100)]) в Awake создаёт GameSessionState и HRGameService.
    В блоке // Init presenters here презентеры получают сервис через Init(HRGameService) и подписываются на события.
    В Start вызывается StartNewGame.
    Остальной код сцены стартует после Awake бутстраппера, поэтому View и презентеры не должны обращаться к сервису в своём Awake.

GameBootstrapper хранит ссылки на презентеры и SO только через [SerializeField] private. Связывание полей выполняют люди в сцене, агент сцены не правит.
8.4. Камеры

Две камеры: Background (чёрный фон, на весь экран) и главная камера с LetterboxCamera (Viewport Rect строго 16:9). Корневые Canvas: Screen Space – Camera, Render Camera = главная. Canvas Scaler 1920×1080, Match 0.5. LetterboxCamera пересчитывается при изменении размера окна. Использует кэшированную камеру, Camera.main в Update не вызывается.
9. UI-слой: View и Presenter

View (MonoBehaviour на префабе): [SerializeField] private ссылки на элементы, публичные методы отображения, C#-события о действиях игрока. Не знает про HRGameService. Кнопки подписываются в OnEnable, отписываются в OnDisable.

Presenter (MonoBehaviour или обычный класс по решению промпта): метод Init(HRGameService). Подписка на события сервиса в Init, отписка в OnDestroy. Подписки только именованными методами, без лямбд. Вызывает методы сервиса в ответ на события View.
9.1. Таблица экранов
Префаб	Presenter (рекомендуемое имя)	Нужен сервис	Основные события сервиса
MainMenuView	MainMenuPresenter	нет	—
SettingsModalView	SettingsPresenter	нет (использует SettingsService)	—
PauseMenuView	PauseMenuPresenter	нет	—
CabinetView	CabinetPresenter	да	OnCandidateInitialized, OnEmotionChanged, OnCardDiscovered
BoardView	BoardPresenter	да	OnCardDiscovered, OnCircleStateChanged, OnConclusionsVerified, OnEconomyChanged
ComputerView	ComputerPresenter	да	OnEconomyChanged, OnEmploymentReportReady, OnPlacementHistoryUpdated
ToastOverlayView	ToastPresenter	да	OnToastNotification
DemoEndView	DemoEndPresenter	да (только подписка на OnDemoFinished)	OnDemoFinished

Мелкие префабы (элементы списков): VacancyCardView, ConclusionCardView, PlacementReviewCardView, PhotoArchiveCardView. Создаются родительским View, собственных презентеров не имеют.

Имена презентеров рекомендательные. Окончательные имена берутся из текста задачи.
9.2. Сортировка
Слой	Sort Order
Обычные экраны	0
Тосты	50
DemoEndView	выше тостов, ниже 100 (например, 90)
Пауза, настройки	≥100

Модалки, тосты, DemoEndView, пауза и настройки используют вложенный Canvas с Override Sorting и GraphicRaycaster. У остальных префабов корневого Canvas нет (DEV_RULES.md §1B).
10. Пауза и ввод

    PlayerInput (Invoke C# Events) только на корне PauseMenuView.prefab. Корень всегда активен, скрывается дочерняя панель.
    Файл ввода: Assets/_Project/Settings/GameInput.inputactions, Action Map Game, action Pause = <Keyboard>/escape. Имя action — константа "Pause".
    Esc: сначала закрыть настройки; если настроек нет, продолжить игру при открытой паузе; иначе открыть паузу.
    Time.timeScale меняется только в PauseMenuPresenter. Возвращается в 1 перед загрузкой Scene_MainMenu и в OnDestroy.
    Возврат в меню из DemoEndView не меняет timeScale сам. Если игра на паузе, она не открыта, поэтому timeScale и так равен 1. Если нужен явный возврат в 1, это решается в промпте DemoEndView, но запрет №15 не нарушается: отдельный вызов должен быть согласован с тем, кто владеет timeScale.
    Корутины и таймеры, которые должны идти на паузе, используют WaitForSecondsRealtime. DOTween в паузе: либо SetUpdate(true), либо не должен идти. Все твины с .SetLink(gameObject).

11. Конец демо

    ProceedAfterReport при nextActionType = 2 вызывает OnDemoFinished.
    DemoEndPresenter показывает DemoEndView.
    Кнопка «Открыть опросник» видна, если surveyUrl не пустой. Открывает ссылку через системный вызов Unity.
    Кнопка «Вернуться в меню» загружает Scene_MainMenu. Состояние и сервис умирают вместе со сценой, новая игра создаёт их заново.
    Итоговые золото и концовка на экране не показываются. Бутстраппер или сервис пишут их через AppLog.Info.

12. Жизненный цикл и очистка

    Подписки на события сервиса и C#-события View снимаются в OnDestroy/OnDisable.
    Твины DOTween привязаны через .SetLink(gameObject).
    Сервис живёт ровно столько, сколько Scene_Gameplay. Нет статических ссылок на него.
    Переход в главное меню уничтожает всё игровое состояние (сцена выгружается).

13. Тестирование

EditMode-тесты в Tests/EditMode покрывают только Core и Data. Тесты сервиса создают его вручную с тестовыми SO (создаются в тесте через ScriptableObject.CreateInstance, не лежат в проекте).

Минимум для P1T:

    золото: награды 300 / 200 / 150 / 0, золото не уменьшается;
    границы EndingCalculator: 300 / 350 / 750 / 800 / 1350 / 1400 / 1800;
    Внимание: расход, нулевой остаток;
    круги и выводы, чистая доска;
    вопросы интервью (повтор игнорируется);
    шар (день, остаток зарядов);
    закрытая вакансия, повторное назначение отклоняется;
    события вызываются после изменения состояния;
    ProceedAfterReport для всех трёх nextActionType, включая OnDemoFinished.

Валидатор контента (P1V) проверяет целостность ID и обязательные данные (каждому кандидату назначена Ideal-вакансия, все ID существуют, нет дубликатов, в банке достаточно вакансий).
14. Как расширять (правила для агента)

    Новый экран: новый префаб (путь назван в задаче), View + Presenter с Init, подписка на существующие события. Если нужного события нет, остановись и спроси: API сервиса после G1 заморожен.
    Новый кандидат или день: только данные (SO и SO_DemoConfig). Код не меняется.
    Новое правило экономики: значение в SO_DemoConfig, а не константа в коде.
    Новое поле в состоянии: требует решения людей (затрагивает будущие сохранения). Не меняй schemaVersion сам.
    Новая зависимость или пакет: запрещено без разрешения (TECH_STACK.md §7, запрет №20).

15. Что подтвердить в P01 (пока не закреплено)

    Точные сигнатуры публичных методов и состав данных событий.
    Содержимое OnDemoFinished (золото и EEnding для лога).
    Структура карточек, кругов, вариантов и вопросов внутри SO_CandidateCase.
    Формат OnEmploymentReportReady (класс результата, золото, отзыв, nextActionType, признак «чистая доска»).
    Как формируются эмоции кандидата (OnEmotionChanged): набор значений.
    Что именно делает UnpackCircle и при каких условиях круг раскрывается.

Ответы записываются в docs/DECISIONS.md до G1.

16. Карта навигации и Delete-Zone (living-docs-governance)

Один факт — один канонический владелец. Не копируй правила между файлами, ссылайся на владельца:

Роль	Канонический файл	За что отвечает
Constitution	AGENTS.md, TECH_STACK.md, DEV_RULES.md	Стек, запреты, цикл агента, белый список скиллов (§6.6), DoD (§7)
Map	docs/ARCHITECTURE.md	Сборки, слои MVP, контракт HRGameService, сцены и префабы
Domain Spec	docs/PROJECT_PASSPORT.md	Правила игры, экономика, тосты, экраны, термины
History	docs/DECISIONS.md	Принятые, отменённые и ожидающие подтверждения решения
Human Guide	TEAM_GUIDE.md	Инструкции для людей (вёрстка, шрифты, Git, кросс-ревью)

Быстрый переход (Что нужно → Куда идти → Чем проверить):

Что нужно	Куда идти	Чем проверить
Понять запрет, версию, конвенцию ID	TECH_STACK.md	grep-проверка DEV_RULES.md §7A
Узнать контракт сервиса или событий	docs/ARCHITECTURE.md §6	EditMode-тесты (P1T)
Узнать экономику, пороги, тосты	docs/PROJECT_PASSPORT.md §3–§6	EndingCalculator / HRGameService тесты
Собрать UI-префаб	DEV_RULES.md §1, §1B, §2	Чек-лист TEAM_GUIDE.md §1.6
Настроить безопасный ECC или проверку §7A	docs/workflow/ECC_GUARDRAILS.md	Вывод проверки в VERIFICATION REPORT

Delete-Zone (умышленно исключено — не возвращать без нового решения в docs/DECISIONS.md):

Концепция / артефакт	Почему исключено	Замена	Условие пересмотра
Синглтоны, .Instance, DontDestroyOnLoad	Мешают сбросу сессии и будущим сохранениям (TS §7 №5)	GameBootstrapper + Init(HRGameService)	Не пересматривать в прототипе
UI Toolkit, IMGUI, Legacy UI.Text	Единый UI-стек для новичков (TS §7 №17)	uGUI + TextMeshPro	Новое решение обоих разработчиков
Screen Space – Overlay на корневых Canvas	Ломает чёрные полосы 16:9	Screen Space – Camera + LetterboxCamera + Background	Новое решение обоих разработчиков
Файловые сохранения, локализация, Cinemachine	Вне объёма прототипа	schemaVersion = 1 (задел), только RU, статичная камера	После демо, по решению команды
Старое ТЗ (6 кандидатов/2 дня, Внимание = 1, синглтоны)	Устаревший черновик	docs/_archive/ (не читать как источник правды)	Архив, не восстанавливать
Глобальные правила ECC (common-*, csharp-*)	Противоречат Unity C# 9, MVP и запретам проекта	Точечный список в DEV_RULES.md §6.6	Только при смене стека/процесса