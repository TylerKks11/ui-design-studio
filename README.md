<p align="center">
  <img src="./assets/banner-v3.jpg" alt="UI/UX Design Studio v3.0.0 — Volumetric 3D Design Engineering Plugin" width="100%" />
</p>

<h1 align="center">UI/UX Design Studio</h1>

<p align="center">
  <strong>Дизайн-инженерная операционная система для Google Antigravity</strong><br/>
  От спецификации и 2.5D/3D-сцен до тактильной физики, локального аудио и визуального ревью тремя субагентами.
</p>

<p align="center">
  <a href="https://github.com/TylerKks11/ui-design-studio/releases/tag/v3.0.0">
    <img src="https://img.shields.io/badge/release-v3.0.0-E68A2E?style=flat-square&labelColor=14161B" alt="Release v3.0.0" />
  </a>
  <img src="https://img.shields.io/badge/skills-7_modules-F2EFE9?style=flat-square&labelColor=14161B" alt="7 Skills" />
  <img src="https://img.shields.io/badge/workflow-3--Agent_Visual_QA-3BB273?style=flat-square&labelColor=14161B" alt="3-Agent Visual QA" />
  <img src="https://img.shields.io/badge/image_assets-Zero_API_Key-E68A2E?style=flat-square&labelColor=14161B" alt="Zero API Key" />
  <img src="https://img.shields.io/badge/host-Google_Antigravity-8F939E?style=flat-square&labelColor=14161B" alt="Google Antigravity" />
</p>

---

## Visual-First `Critical-Gate` Pipeline

Код больше не пишется вслепую — и качество больше не оценивается «по классам».  
Перед каждым нетривиальным экраном или виджетом включается 5-фазный цикл **`spec-driven-ui-motion`**:

```mermaid
flowchart LR
  S0["0. Spec Gate\ndesign-architect + motion-engineer\n(Devil's Advocate, 3+ риска)"] --> S1["1. Build\nТокены, < 350 строк,\nunit-тесты логики"]
  S1 --> S2A["2A. Live Browser QA\n1440 / 1280 / <1024px\nскриншоты ДО ревью"]
  S2A --> S2B["2B. Dual Review\nОба эксперта смотрят\nреальные пиксели"]
  S2B --> S3["3. qa-gatekeeper\nТесты + сборка +\nPASS / CONDITIONAL / BLOCKED"]
```

> Три уровня строгости: **`Fast-Path`** (опечатка / 1 токен) · **`Standard-Gate`** (локальное улучшение) · **`Critical-Gate [Devil's Advocate]`** (оболочка, экраны, Motion-виджеты, Drag-and-Drop).

---

## Почему `v3.0.0` меняет качество UI

| Типовая генерация ИИ | UI/UX Design Studio `v3.0.0` |
| :--- | :--- |
| Пишет код сразу, потом бесконечно чинит «заплатки» | Сначала двусторонняя спецификация и **≥ 6 рисков `Devil's Advocate`** до первой строки кода |
| Оценивает результат вслепую, читая только JSX/CSS | **Visual-First QA:** все 3 субагента открывают реальные скриншоты живого браузера |
| Плоский тёмный фон с простынями серого текста | **2.5D/CSS-3D фон** через встроенный `image-generator` (zero `GEMINI_API_KEY`) + **`Widget-First`** |
| Голый `<h1>`, плоские таблетки и тонкие 1px иконки | Скульптурный SVG-логотип, текстурированные 3D-блоки, скошенные переключатели и duotone-иконки |
| Дублирующиеся шильдики вроде `SELECTED` на активной строке | **`Zero Redundant Encoding`:** микро-плашки остаются только для независимых сигналов (`LIVE`, `ON`) |
| `Inter`, `#000000`, фиолетово-розовый неон и эмодзи | Тонированный карбон, 1 сдержанный акцент (`sat < 80%`), кириллица (`Tektur`, `Onest`, `JetBrains Mono`) |
| «Деревянные» ховеры, `scale(0)` и `useState` на `mousemove` | Кривые Эмиля Ковальского (`--ease-out`), 3D-ход `:active`, параллакс на `useMotionValue` + `useSpring` |

---

## 4 готовых сценария (скопируй и запускай)

### 1. Новый экран с полным 3-агентным контролем
```text
Спроектируй новый рабочий экран / панель управления по циклу spec-driven-ui-motion (Critical-Gate с 3 субагентами и живым визуальным QA).
```
**Что произойдёт:** `design-architect` и `motion-engineer` параллельно составят `docs/specs/<slug>.md` с рисками `Devil's Advocate` → после твоего утверждения агент соберёт модули `< 350` строк → поднимет dev-сервер и отснимет `1440×900`, `1280×800`, `< 1024px` → оба эксперта проверят код и пиксели → `qa-gatekeeper` прогонит тесты/сборку и выдаст вердикт.

### 2. Объёмная 2.5D/3D-сцена без текстового слопа
```text
Собери объёмный 2.5D/3D интерфейс с кастомным фоном, скульптурным логотипом и интерактивными виджетами вместо абзацев текста (volumetric-scene-craft).
```
**Что произойдёт:** встроенный `image-generator` (без внешних ключей API) сгенерирует фоновую 3D-сцену и монохромную текстуру материала под твои `tokens.css` → соберутся 4-плановый курсорный параллакс, векторный логотип с фасками/тенями, `HardwareChassis` со скосами `45°` и скользящим бликом, 3D-переключатели со сферическими LED и кастомные SVG-иконки.

### 3. Тактильный виджет + локальные UI-звуки
```text
Собери интерактивный виджет по правилам emil-design-eng, проверь бесплатные паттерны DesignBookmark Motion и подбери короткие CC0-звуки Openverse с SoundToggle.
```
**Что произойдёт:** быстрый оффлайн-поиск по индексу из 97 виджетов, чистая пружинная физика без `scale(0)` и `ease-in`, скачивание `.mp3` в `public/audio/` с проверкой лицензии и тумблер звука (0 звуков на `hover`/`scroll`).

### 4. Безопасный редизайн или импорт из Figma
```text
Сделай редизайн существующей страницы без изменения логики, форм и SEO-заголовков H1. Токены сними напрямую из проекта / Figma.
```
**Что произойдёт:** обход генерации чужой палитры — плагин снимает реальные CSS-переменные / Tailwind `@theme` / переменные Figma MCP, переводит виджеты на токены бренда и сохраняет 100% обработчиков и контрактов.

---

## Архитектура из 7 скиллов

| Скилл | Роль в конвейере |
| :--- | :--- |
| **`spec-driven-ui-motion`** | Сквозной сценарий `Fast-Path` / `Standard-Gate` / `Critical-Gate [Devil's Advocate]`, 3 роли субагентов, шаблон спецификации и Visual-First Browser QA |
| **`ui-ux-pro-max`** | Генерация `MASTER.md` / `tokens.css` (`80` стилей, `194` палитры, `74` шрифтовые пары, `141` UX-гайд, `23` стека) или импорт бренда / Figma |
| **`design-taste-frontend`** | Анти-слоп фильтр (`DESIGN_VARIANCE = 9`, `ANTI-CENTER BIAS`, `Widget-First`, `Zero Redundant Encoding`, мобильный коллапс) |
| **`volumetric-scene-craft`** | 2.5D/CSS-3D фоны, текстуры материалов, скульптурная SVG-типографика, 3D-блоки, скошенные контролы и duotone-иконки (zero `GEMINI_API_KEY`) |
| **`emil-design-eng`** | Физика Эмиля Ковальского, 12 токен-шаблонов **Motion Primitives**, 97 идей **DesignBookmark Motion**, **Openverse Audio API** |
| **`animate`** | Пошаговое проектирование переходов, кривых, прерываемости и рецепты анимаций (`RECIPES.md`) |
| **`antigravity-design-expert`** | Пространственное стекло (`Liquid Glass`), фиксированный микро-шум фона и защита логики существующих приложений |

---

<details>
<summary><strong>CLI-инструменты (Python 3.x, без сторонних pip-пакетов)</strong></summary>

```powershell
# 1. Сгенерировать дизайн-систему с нуля
python "$env:USERPROFILE\.gemini\config\plugins\ui-design-studio\skills\ui-ux-pro-max\scripts\search.py" "<ниша и настроение>" --design-system --persist -p "<Project Name>" --output-dir "<проект>" --tokens css --variance 9 --motion 7 --density 3

# 2. Установить локальные шаблоны Motion Primitives / SoundToggle
python "$env:USERPROFILE\.gemini\config\plugins\ui-design-studio\skills\emil-design-eng\scripts\add_template.py" --list
python "$env:USERPROFILE\.gemini\config\plugins\ui-design-studio\skills\emil-design-eng\scripts\add_template.py" --project "<проект>" animated-background transition-panel sliding-number sound-toggle

# 3. Оффлайн-поиск бесплатных микро-виджетов DesignBookmark Motion
python "$env:USERPROFILE\.gemini\config\plugins\ui-design-studio\skills\emil-design-eng\scripts\designbookmark_motion.py" search "copy button" --free-only
python "$env:USERPROFILE\.gemini\config\plugins\ui-design-studio\skills\emil-design-eng\scripts\designbookmark_motion.py" fetch copy-button

# 4. Поиск и скачивание открытых UI-звуков (Openverse CC0 / CC-BY)
python "$env:USERPROFILE\.gemini\config\plugins\ui-design-studio\skills\emil-design-eng\scripts\openverse_audio.py" search "ui click" --max-ms 2500
python "$env:USERPROFILE\.gemini\config\plugins\ui-design-studio\skills\emil-design-eng\scripts\openverse_audio.py" download "<uuid-или-url>" --out "<проект>\public\audio\click.mp3" --credits "<проект>\CREDITS.md"
```

</details>

<details>
<summary><strong>Структура репозитория</strong></summary>

```text
ui-design-studio/
├── plugin.json                         # Манифест плагина v3.0.0 и стартовые промпты
├── README.md                           # Витрина и документация
├── CHANGELOG.md                        # Описание релиза v3.0.0 и история версий
├── assets/
│   └── banner-v3.jpg                   # Фирменный 3D hero-баннер
├── rules/
│   └── AGENTS.md                       # Единый регламент (Этапы 1–3, Spec-Driven 3-Agent QA)
└── skills/
    ├── spec-driven-ui-motion/          # NEW v3.0: Spec Gate, 3 субагента, Visual-First QA
    ├── volumetric-scene-craft/         # NEW v3.0: 2.5D/CSS-3D сцены, текстуры, SVG, 3D-контролы
    ├── ui-ux-pro-max/                  # Генератор дизайн-систем и search.py
    ├── design-taste-frontend/          # Анти-слоп фильтр, Widget-First, Zero Redundant Encoding
    ├── emil-design-eng/                # Физика, templates/, data/, scripts/
    ├── animate/                        # Проектирование переходов и RECIPES.md
    └── antigravity-design-expert/      # Liquid Glass и защита логики редизайна
```

</details>

---

## Установка и обновление

**Windows (PowerShell):**
```powershell
git clone https://github.com/TylerKks11/ui-design-studio.git "$env:USERPROFILE\.gemini\config\plugins\ui-design-studio"
```

**macOS / Linux:**
```bash
git clone https://github.com/TylerKks11/ui-design-studio.git "$HOME/.gemini/config/plugins/ui-design-studio"
```

**Обновление до `v3.0.0`:**
```bash
git -C "$HOME/.gemini/config/plugins/ui-design-studio" pull origin main
```

---

## Благодарности и первоисточники

- [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) · [emilkowalski/skills](https://github.com/emilkowalski/skills) · [ibelick/motion-primitives](https://github.com/ibelick/motion-primitives)
- [google-gemini/demolab](https://github.com/google-gemini/demolab) (`nano-banana-parallax`) · [celesteimnskirakira/paper-shadowbox](https://github.com/celesteimnskirakira/paper-shadowbox) · [maobao-ai/banana3-3d-poster](https://github.com/maobao-ai/banana3-3d-poster) · [BeatAPI/awesome-nano-banana-3-prompts](https://github.com/BeatAPI/awesome-nano-banana-3-prompts)
- [DesignBookmark Motion](https://designbookmark.com/motion) · [Openverse Audio API](https://api.openverse.org) · Собрано и развивается [@TylerKks11](https://github.com/TylerKks11)
