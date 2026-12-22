---
name: spec-driven-ui-motion
description: >-
  Universal spec-driven UI architecture, motion engineering, visual-first live
  browser QA, and 3-subagent Devil's Advocate workflow for any frontend/UI
  project. Runs live dev-server screenshots BEFORE all three reviewers
  (design-architect, motion-engineer, qa-gatekeeper) inspect the work. Use when
  designing, redesigning, adding, or refactoring any UI screen, shell,
  interactive widget, navigation flow, or major visual surface before writing
  implementation code.
---

# Spec-Driven UI, Motion & Visual QA Workflow

Универсальный регламент разработки интерфейсов и интерактивных виджетов с тремя специализированными субагентами (**`design-architect`**, **`motion-engineer`**, **`qa-gatekeeper`**), обязательным **визуальным прогоном через dev-сервер + `browser` субагент ДО ревью** и жёстким режимом **`Devil's Advocate`** на критических шагах.

> **Совместимость:** Подходит для любого UI-проекта (`React`, `Next.js`, `Vite`, `Vue`, `Svelte`, `desktop webview`, чистый HTML/CSS). Работает в паре с `ui-ux-pro-max`, `design-taste-frontend`, `volumetric-scene-craft`, `emil-design-eng`, `animate` и `antigravity-design-expert`.

---

## 1. Три уровня строгости (`Fast-Path` / `Standard-Gate` / `Critical-Gate`)

| Уровень | Когда применять | Как действовать |
|---|---|---|
| **`Fast-Path`** | Опечатка, 1 отступ, замена 1 цвета/токена, 1 строка без смены структуры и поведения | Главный агент правит напрямую без запуска 3 субагентов, затем прогоняет минимальную проверку (`typecheck` / визуальный контроль) |
| **`Standard-Gate`** | Простой подэкран, локальное визуальное улучшение или переиспользуемый компонент без сложной физики/навигации | Краткий `docs/specs/<step-slug>.md` → утверждение пользователем → реализация → **визуальный прогон (`dev server` + `browser`)** → `qa-gatekeeper` |
| **`Critical-Gate [Devil's Advocate]`** *(по умолчанию для новой оболочки, экранов, Motion-виджетов и любых нетривиальных изменений)* | Оболочка приложения, новый экран, интерактивный виджет, Drag-and-Drop, переработка подсветки/навигации, модалка/дровер, любой узел с риском регрессии UX | Полный **Visual-First 5-фазный цикл** ниже с флагом **`[CRITICAL / DEVIL'S ADVOCATE]`** (минимум 3 конкретных риска от каждого эксперта) + обязательные скриншоты для **всех 3 субагентов** |

---

## 2. Регистрация 3 субагентов (1 раз за сессию)

Субагенты, созданные через `define_subagent`, живут в рамках текущей сессии. Перед первым запуском `Standard-Gate` / `Critical-Gate` в новом чате прочитай нужные промпты и зарегистрируй недостающих субагентов:

1. **`design-architect`** (`EnableWriteTools: false`, `EnableMCPTools: false`, `EnableSubagentTools: false`)
   - Промпт: [agent-design-architect.md](./references/agent-design-architect.md)
2. **`motion-engineer`** (`EnableWriteTools: false`, `EnableMCPTools: false`, `EnableSubagentTools: false`)
   - Промпт: [agent-motion-engineer.md](./references/agent-motion-engineer.md)
3. **`qa-gatekeeper`** (`EnableWriteTools: true`, строго **без редактирования файлов проекта** — только проверочные команды и анализ скриншотов/отчётов; `EnableMCPTools: false`, `EnableSubagentTools: false`)
   - Промпт: [agent-qa-gatekeeper.md](./references/agent-qa-gatekeeper.md)

> **Правило разделения записи:** Код проекта редактирует **ТОЛЬКО главный агент**.

---

## 3. Полный Visual-First 5-фазный цикл (`Critical-Gate`)

### Фаза 0 — `Spec Gate` (`docs/specs/<step-slug>.md`)
1. Запусти **параллельно** через `invoke_subagent`:
   - `design-architect` с флагами `[MODE: SPEC] [CRITICAL / DEVIL'S ADVOCATE]`.
   - `motion-engineer` с флагами `[MODE: SPEC] [CRITICAL / DEVIL'S ADVOCATE]`.
   *(В `Critical-Gate` каждый обязан вскрыть минимум 3 конкретных риска или слабых места.)*
2. Главный агент **разрешает противоречия** (приоритет: **безопасность и регрессия > ясность UX и доступность > выразительность эффекта**) и формирует спецификацию `docs/specs/<step-slug>.md` *(или в директории спецификаций проекта)* строго по шаблону [spec-template.md](./references/spec-template.md).
3. **СТОП:** покажи спецификацию пользователю и **не пиши код реализации**, пока пользователь её не утвердит.

### Фаза 1 — Реализация (только главный агент)
- Реализуй строго утверждённую спецификацию `docs/specs/<step-slug>.md`.
- Соблюдай `MASTER.md` / `tokens.css`, лимит **`< 350` строк на компонент**, принципы `Widget-First`, `Zero Redundant Encoding` и `volumetric-scene-craft`.
- При появлении чистой логики, математики или геометрии сразу покрывай её unit-тестами (`node --test` / `vitest` / тестовый раннер проекта).
- Не ломай существующие контракты, формы, роутинг, обработчики событий и SEO-заголовки `H1`.

### Фаза 2А — Обязательный живой визуальный прогон (`dev server` + `browser` субагент, ДО ревью)
Чтобы **все три субагента** (`design-architect`, `motion-engineer`, `qa-gatekeeper`) реально видели пиксели и поведение интерфейса, а не только читали код:
1. Главный агент запускает dev-сервер проекта (например `npm run dev` с `IsDaemon: true`, `BypassSandbox: true`, чтобы порт был доступен встроенному браузеру).
2. После получения URL (например `http://127.0.0.1:5173` или порт из конфига проекта) главный агент вызывает встроенный субагент **`browser`** (`Model: "flash"`) со сценарием из Части 3 спецификации:
   - проверить рендер страницы и отсутствие ошибок в консоли (`console.error` / uncaught exceptions = `0`, `0` упавших сетевых запросов, включая сгенерированные ассеты и аудио);
   - проверить отсутствие горизонтального скролла (`scrollWidth <= clientWidth`) на **`1440×900`**, **`1280×800`** и узком окне **`< 1024px`**;
   - прокликать ключевые интерактивные сценарии спецификации (выбор элементов, подсветка состояний, поповеры/дроверы, hover/active/focus, Drag-and-Drop при наличии);
   - сделать скриншоты ключевых состояний (и узкого окна).
3. Главный агент проверяет `BROWSER_HOST_FACTS`, открывает подтверждённые скриншоты через **`read_file`** для первичной оценки и фиксирует точные пути скриншотов.
4. По окончании прогона (если пользователь не просил оставить превью открытым) главный агент **останавливает** dev-сервер через `manage_task` (`Action: "kill"`).

### Фаза 2Б — Независимое ревью двумя экспертами по коду и реальным скриншотам
Запусти **параллельно**:
- `design-architect` в режиме `[MODE: REVIEW] [CRITICAL / DEVIL'S ADVOCATE]`.
- `motion-engineer` в режиме `[MODE: REVIEW] [CRITICAL / DEVIL'S ADVOCATE]`.

Передай обоим путь к `docs/specs/<step-slug>.md`, список изменённых/созданных файлов, **подтверждённые пути скриншотов из `BROWSER_HOST_FACTS`** и резюме прогона `browser` (`console.error`, сетевые запросы, `scrollWidth`, результаты кликов). Оба эксперта **обязаны открыть скриншоты через `read_file`**, проверить закрытие всех рисков из Фазы 0 и вернуть замечания с `файл:строка` (или указанием скриншота) и уровнем критичности (`P0 Blocker` / `P1 Major` / `P2 Polish`).

### Фаза 3 — Единые ворота тестирования (`qa-gatekeeper`)
1. **Снимок чистоты файлов ДО вызова `qa-gatekeeper`:** главный агент фиксирует состояние рабочих файлов (`git status -s` или mtime целевых файлов).
2. Передай `qa-gatekeeper`:
   - путь к `docs/specs/<step-slug>.md`;
   - список изменённых файлов и затронутых подсистем;
   - полные отчёты `design-architect` и `motion-engineer` из Фазы 2Б;
   - **подтверждённые пути скриншотов из `BROWSER_HOST_FACTS`** и резюме прогона `browser` из Фазы 2А.
3. `qa-gatekeeper` прогоняет команды проекта (typecheck, unit-тесты, build), **инспектирует скриншоты** через `read_file`, проверяет закрытие всех `Devil's Advocate`-рисков, объединяет оба ревью и выдаёт **единый QA Gate Report**:
   - **`PASS`** — автотесты зелёные, визуальный прогон без критичных дефектов, `0` ошибок консоли, `0` горизонтального скролла, `0` `P0`, `0` критичных `P1`, `Devil's Advocate`-риски закрыты.
   - **`CONDITIONAL`** — автотесты зелёные, `0` `P0`, есть неблокирующие `P1`/`P2` (чётко перечислены пользователю).
   - **`BLOCKED`** — упал тест/сборка, пропущен визуальный прогон, есть ошибки консоли / горизонтальный скролл / визуальная поломка, либо остался `P0`.
4. **Контроль неизменности файлов ПОСЛЕ вызова `qa-gatekeeper`:** главный агент повторно сверяет состояние файлов и убеждается, что `qa-gatekeeper` **не изменил ни одного файла проекта**.
5. **Лимит авто-исправлений: максимум 2 итерации.** Если после двух раундов фиксов (с повторным визуальным прогоном для затронутых сцен) всё ещё `BLOCKED`, остановись и эскалируй проблему пользователю.

---

## 4. Шаблон и справочники

- [spec-template.md](./references/spec-template.md) — канонический эталон шаблона спецификации.
- [agent-design-architect.md](./references/agent-design-architect.md) — системный промпт **`design-architect`**.
- [agent-motion-engineer.md](./references/agent-motion-engineer.md) — системный промпт **`motion-engineer`**.
- [agent-qa-gatekeeper.md](./references/agent-qa-gatekeeper.md) — системный промпт **`qa-gatekeeper`**.
