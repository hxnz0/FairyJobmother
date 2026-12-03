# docs/workflow/ECC_GUARDRAILS.md — Безопасный ECC и автопроверки для «Fairy Jobmother»

> **Статус:** памятка к решению `C2` (`proposed` в `docs/DECISIONS.md`) и `DEV_RULES.md` §6.6 / §7A.
> **Принцип:** из ECC берём только детерминированные проверки, гигиену контекста, управление документацией и защитные хуки. Глобальные правила ECC (`common-*`, `csharp-*`) и автозапуск субагентов к этому проекту **не применяются** (`TECH_STACK.md` §7 №24).

---

## 1. Автопроверка `DEV_RULES.md` §7A (Unity-адаптация `verification-loop`)

Запускайте из корня Unity-репозитория (PowerShell) перед заполнением блока `VERIFICATION REPORT` в отчёте (`DEV_RULES.md` §6.4):

```powershell
$roots = @("Assets\_Project\Scripts", "Assets\_Project\Data") | Where-Object { Test-Path $_ }
if (-not $roots) { Write-Host "Папки Assets/_Project/Scripts и Data ещё не созданы (пропуск)."; return }

$checks = @(
  @{ Name = "Singleton / DDOL (TS #5)";        Pattern = '\.Instance\b|DontDestroyOnLoad';                         Exclude = '' },
  @{ Name = "Direct Debug.Log* (TS #12)";      Pattern = '\bDebug\.Log(Warning|Error|Exception|Assertion)?\s*\(';  Exclude = 'AppLog\.cs$' },
  @{ Name = "Find* / SendMessage (TS #1)";     Pattern = 'GameObject\.Find|Find(First|Any|Objects?)?(Object)?ByType|FindObjectOfType|(Send|Broadcast)Message(Upwards)?'; Exclude = '' },
  @{ Name = "Legacy Input (TS #3)";            Pattern = '\bUnityEngine\.Input\b|\bInput\.Get(Key|Mouse|Axis|Button)'; Exclude = '' },
  @{ Name = "Time.timeScale (TS #15)";         Pattern = 'Time\.timeScale';                                        Exclude = 'PauseMenuPresenter\.cs$' },
  @{ Name = "Resources.Load (TS #14)";         Pattern = '\bResources\.Load';                                      Exclude = '' },
  @{ Name = "BinaryFormatter (TS #16)";        Pattern = '\bBinaryFormatter\b';                                    Exclude = '' },
  @{ Name = "Legacy UI.Text / UITK (TS #17)";  Pattern = 'UnityEngine\.UIElements|UnityEngine\.UI\.Text\b';        Exclude = '' },
  @{ Name = "C# record / init (TS §5)";        Pattern = '\brecord\s+\w+|\binit\s*;';                              Exclude = '' },
  @{ Name = "Serialized Dict/HashSet (TS #10)";Pattern = '\[SerializeField\].*(Dictionary|HashSet)<';              Exclude = '' },
  @{ Name = "Public field check (TS #8)";      Pattern = '^\s*public\s+(?!class|struct|enum|interface|event|static|const|readonly|abstract|sealed|virtual|override|async|void|[\w<>]+\s+\w+\s*[\(\{=])[\w<>\[\]]+\s+\w+\s*;'; Exclude = '' }
)

$files = Get-ChildItem -Path $roots -Recurse -Filter "*.cs"
$failed = $false
foreach ($c in $checks) {
  $hits = $files |
    Where-Object { -not $c.Exclude -or $_.FullName -notmatch $c.Exclude } |
    Select-String -Pattern $c.Pattern
  if ($hits) {
    $failed = $true
    Write-Host "[FAIL] $($c.Name):" -ForegroundColor Red
    $hits | ForEach-Object { Write-Host "  $($_.Path):$($_.LineNumber): $($_.Line.Trim())" }
  } else {
    Write-Host "[PASS] $($c.Name)" -ForegroundColor Green
  }
}

# Отдельная проверка DOTween .SetLink (TS #18): ищем строки с .DO*, рядом с которыми нет SetLink
$tweenHits = $files | Select-String -Pattern '\.DO[A-Z]\w*\(' | Where-Object { $_.Line -notmatch 'SetLink' }
if ($tweenHits) {
  Write-Host "[WARN] Проверьте наличие .SetLink(gameObject) в цепочках DOTween (TS #18):" -ForegroundColor Yellow
  $tweenHits | ForEach-Object { Write-Host "  $($_.Path):$($_.LineNumber): $($_.Line.Trim())" }
} else {
  Write-Host "[PASS] DOTween .SetLink (TS #18)" -ForegroundColor Green
}

# Проверка области изменений (Diff Scope)
Write-Host "`n--- git status --short ---"
git status --short
```

> **Ограничение grep-проверки:** парность `+=` / `-=` на событиях (TS §7 №7), запрет `?.`/`??` на `UnityEngine.Object` (TS №9) и отсутствие аллокаций внутри `Update` (TS №13) проверяются глазами по диффу изменённых файлов.

---

## 2. GateGuard в Antigravity (защита от правок «вслепую» и поломки API после G1)

В плагине ECC для Antigravity хук `pre:edit-write:gateguard-fact-force` уже зарегистрирован в `hooks.json` (`C:/Users/qunta/.gemini/config/plugins/ecc/hooks.json`), но в профиле `minimal` (`ecc/setup.json`) он неактивен.

Если команда решит включить профиль `standard` для механической проверки перед первой правкой каждого `.cs`-файла (особенно **после ворот G1**, когда API `HRGameService` заморожен), задайте переменные окружения:

```text
GATEGUARD_BASH_ROUTINE_DISABLED=1
GATEGUARD_EXEMPT_GLOBS=**/Tests/**,**/docs/**
GATEGUARD_FACT_FORCE_FULL_DENIALS=3
```

- Если GateGuard мешает разовой настройке/переносу файлов, его можно временно отключить на сессию через `ECC_GATEGUARD=off`.

---

## 3. Шаблоны локальных правил Hookify (для Claude Code / ECC Hook Runtime)

> **Важно про совместимость:** текущий мост Antigravity (`antigravity-hook-bridge.js`) **не исполняет** `.claude/hookify.*.local.md` — в Antigravity работают только хуки из `hooks.json` (`pre:bash:dispatcher`, `gateguard-fact-force`, `config-protection`, `doc-file-warning`, `stop:*`). Эти шаблоны полезны, если кто-то из команды работает через Claude Code с ECC.
> Добавьте `.claude/*.local.md` в `.gitignore`.

### `.claude/hookify.block-git-mutations.local.md`
```markdown
---
name: block-git-mutations
enabled: true
event: bash
action: block
pattern: \bgit\s+(commit|push|merge|checkout|reset)\b
---
Запрещено `TECH_STACK.md` §7 №22: `git commit/push/merge/checkout/reset` выполняют только люди.
```

### `.claude/hookify.block-protected-unity-files.local.md`
```markdown
---
name: block-protected-unity-files
enabled: true
event: file
action: block
conditions:
  - field: file_path
    operator: regex_match
    pattern: (\.(unity|meta|asset|asmdef|inputactions)$|(^|[\\/])(ProjectSettings|Packages)[\\/]|(^|[\\/])(AGENTS|TECH_STACK|DEV_RULES|TEAM_GUIDE)\.md$)
---
Запрещено `TECH_STACK.md` §7 №19 и `AGENTS.md`: не правь сцены, `.meta`, `.asset`, `.asmdef`, `.inputactions`, `ProjectSettings/`, `Packages/` и файлы правил напрямую.
```

### `.claude/hookify.block-forbidden-unity-apis.local.md`
```markdown
---
name: block-forbidden-unity-apis
enabled: true
event: file
action: block
conditions:
  - field: file_path
    operator: regex_match
    pattern: \.cs$
  - field: new_text
    operator: regex_match
    pattern: (GameObject\.Find|FindObjectOfType|FindFirstObjectByType|FindAnyObjectByType|SendMessage|BroadcastMessage|DontDestroyOnLoad|Resources\.Load|BinaryFormatter|UnityEngine\.Input\.)
---
Нарушение `TECH_STACK.md` §7: запрещённый Unity API. Используй `[SerializeField]`, `Init(...)` и New Input System.
```

### `.claude/hookify.warn-debug-log.local.md`
```markdown
---
name: warn-debug-log
enabled: true
event: file
action: warn
conditions:
  - field: file_path
    operator: regex_match
    pattern: \.cs$
  - field: new_text
    operator: regex_match
    pattern: Debug\.Log(Warning|Error|Exception)?\s*\(
---
Напоминание `TECH_STACK.md` §7 №12: прямой `Debug.Log*` разрешён только внутри `AppLog.cs`. В остальном коде используй `AppLog`.
```

---

## 4. Handoff между чатами через `ecc_ecc-memory` (`unified-memory`)

Если чат подходит к 40–50% контекста (`DEV_RULES.md` §6.7) и задачу нужно перенести в новый чат (или другому разработчику / в другой харнесс), сохраните компактный handoff:

- **Что писать:** ветка, цель задачи, какие файлы изменены, результаты `VERIFICATION REPORT` (что реально проверено, а что `NOT PERFORMED`), блокеры, следующий конкретный шаг.
- **Чего НЕ писать:** секреты, токены, полные листинги кода и «новые правила».
- **Граница доверия:** сохранённая память — **только вспомогательный контекст передачи**. При любом расхождении с `TECH_STACK.md`, `DEV_RULES.md`, `docs/DECISIONS.md` или актуальным кодом побеждают файлы репозитория.

---

## 5. Как отключить конфликтующие глобальные правила ECC на машине (`config-gc`)

Если ECC установлен в профиле `full` (например, в `C:/Users/qunta/.gemini/config/plugins/ecc/rules/`), его глобальные правила автоматически попадают в контекст каждого чата, сжигают лимит токенов и спорят с `TECH_STACK.md`.

**Безопасное отключение (soft-disable с возможностью отката):**

1. Переименуйте конфликтующие файлы правил, добавив суффикс `.disabled` (ничего не удаляйте окончательно):
   - Все 10 общих правил, спорящих с проектом: `common-agents.md`, `common-code-review.md`, `common-coding-style.md`, `common-development-workflow.md`, `common-git-workflow.md`, `common-hooks.md`, `common-patterns.md`, `common-performance.md`, `common-security.md`, `common-testing.md` (или как минимум 5 прямо конфликтующих: `common-coding-style.md`, `common-testing.md`, `common-agents.md`, `common-git-workflow.md`, `common-patterns.md`).
   - Все `.NET/ASP.NET` правила: `csharp-coding-style.md`, `csharp-hooks.md`, `csharp-patterns.md`, `csharp-security.md`, `csharp-testing.md`.
   - При желании — нерелевантные языки (`angular-*`, `arkts-*`, `cpp-*`, `dart-*`, `fsharp-*`, `golang-*`, `java-*`, `kotlin-*`, `nuxt-*`, `perl-*`, `php-*`, `python-*`, `ruby-*`, `rust-*`, `swift-*`, `typescript-*`).
2. Зафиксируйте переименованные файлы в локальном логе (по принципу `config-gc`), чтобы при работе над другими проектами легко вернуть их обратно.
3. Перезапустите сессию / плагины, чтобы очистить стартовый контекст.
4. Для **Codex** дополнительно проверьте, что в `~/.codex` и `.agents/skills/` нет дубликатов ECC-правил (`TEAM_GUIDE.md` §5.4).
