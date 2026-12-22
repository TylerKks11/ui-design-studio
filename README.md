# UI/UX Design Studio

**Флагманский дизайн-инженерный плагин для Google Antigravity (`v3.0.0`)**  
Полноценная операционная система для разработки интерфейсов: от **спецификации и дизайн-токенов** до **объёмных 2.5D/3D-сцен, графических контролов, тактильной физики, UI-звука и обязательного визуального ревью тремя субагентами по реальным скриншотам**.

> **Стек по умолчанию:** `React + Vite / Next.js + Tailwind CSS + Motion (motion/react) + Motion Primitives + Base UI + Sonner`  
> *(Универсален для любых веб-приложений, дашбордов, десктопных webview-оболочек и чистого HTML/CSS/WAAPI.)*

---

## Что нового в `v3.0.0`

1. **Новый сквозной сценарий `spec-driven-ui-motion` (3 субагента + Visual-First QA):**
   - Три уровня строгости: **`Fast-Path`** / **`Standard-Gate`** / **`Critical-Gate [Devil's Advocate]`**.
   - Код не пишется до утверждения двусторонней спецификации (`design-architect` + `motion-engineer`, минимум по 3 конкретных риска от каждого).
   - **Живой браузерный прогон (`dev server` + `browser`) идёт ДО ревью**, чтобы **все 3 субагента** (`design-architect`, `motion-engineer`, `qa-gatekeeper`) реально смотрели пиксели через `read_file`, а не только читали код.
   - `qa-gatekeeper` работает с контролем неизменности файлов проекта до/после запуска и выносит вердикт `PASS` / `CONDITIONAL` / `BLOCKED`.
2. **Новый скилл `volumetric-scene-craft` (работает БЕЗ внешних `GEMINI_API_KEY`):**
   - Живые 2.5D / CSS-3D многослойные фоны (встроенный `image-generator` аккаунта Antigravity + архитектурная сетка + направленный свет + вуаль читаемости + GPU-параллакс на `useMotionValue` / `useSpring`).
   - Скульптурный заглавный знак на SVG-кривых, фасках, металлических градиентах, экструзии тени и specular-кромке вместо плоского `<h1>`.
   - Живые 3D-блоки (`HardwareChassis`): сгенерированная текстура материала (`chassis-plate.jpg`), скосы `45°`, нижний 3D-цоколь, болты, интерактивный 3D-наклон и скользящий блик.
   - Графически проработанные скошенные `45°` 3D-переключатели, микро-плашки со сферическими LED-линзами и кастомные многослойные SVG-иконки.
3. **Закон `Widget-First, Zero Text Slop & Zero Redundant Encoding`:**
   - Никаких простыней объяснительного текста и серых подписей-заполнителей — только иконки, тактильные виджеты, контролы и короткий доброжелательный микрокопирайт.
   - Никакого дублирования очевидных состояний: если выбранная строка уже выделена `3px` рельсом, тинтом и ярким текстом — лишний бейдж `SELECTED` / `ОТКРЫТ` не ставится; микро-плашки остаются только для независимых фоновых сигналов (`LIVE`, `ON`).

---

## Обычная генерация ИИ vs UI/UX Design Studio v3.0

| Обычная генерация ИИ | С плагином UI/UX Design Studio v3.0 |
| :--- | :--- |
| Сразу пишет код, потом «чинит» заплатками | Сначала `Spec Gate` (`design-architect` + `motion-engineer` в `Devil's Advocate`) |
| Оценивает интерфейс «вслепую» по классам в коде | **Visual-First QA:** живой `dev server` + `browser` скриншоты для **всех 3 субагентов** |
| Плоский тёмный квадрат с абзацами текста | Живой 2.5D/CSS-3D фон + **Widget-First** + **Zero Redundant Encoding** |
| Голый `<h1>`, шаблонные таблетки и 1px иконки | Скульптурный SVG-логотип, 3D-текстурированные блоки, скошенные переключатели, многослойные иконки |
| Дефолтный `Inter`, `#000000`, фиолетовый неон | Тонированные поверхности, 1 сдержанный акцент (`sat < 80%`), кириллическая типографика (`Tektur`, `Onest`, `Geist`, `JetBrains Mono`) |
| «Деревянные» ховеры, `scale(0)` и `ease-in` | Физика Эмиля Ковальского: `--ease-out`, 3D-ход `:active`, `useMotionValue` без `useState` на `pointermove` |
| Самописные багованные вкладки и поповеры | Токен-шаблоны **Motion Primitives** + каталог **DesignBookmark Motion** (97 идей) |
| Немые клики или внешние аудио-CDN | **Openverse Audio API**: локальные `.mp3` (`CC0`/`CC-BY`) + обязательный `SoundToggle` |

---

## 7 встроенных скиллов в едином конвейере

1. **`spec-driven-ui-motion`** — сквозной сценарий разработки (`Fast-Path` / `Standard-Gate` / `Critical-Gate [Devil's Advocate]`), 3 роли субагентов, канонический шаблон спецификации и протокол Visual-First Browser QA.
2. **`ui-ux-pro-max`** — генератор дизайн-систем (`MASTER.md`, `tokens.css`, `tokens.json`) с локальными базами (`80` стилей, `194` палитры, `74` шрифтовые пары, `141` UX-гайд, `105` иконок, `25` графиков, `23` стека) или импорт существующего бренда (код / Tailwind / **Figma**).
3. **`design-taste-frontend`** — анти-слоп фильтр композиции (`DESIGN_VARIANCE = 9`, `NO 3-Column Card Layouts`, `ANTI-CENTER BIAS`, `Widget-First`, `Zero Redundant Encoding`, `loading`/`empty`/`error`/:active, мобильный коллапс).
4. **`volumetric-scene-craft`** — живые 2.5D/CSS-3D сцены через встроенный `image-generator` (zero `GEMINI_API_KEY`), база промпт-рецептов, скульптурная SVG-типографика, 3D `HardwareChassis`, скошенные 3D-переключатели, микро-плашки со сферическими LED и кастомные duotone SVG-иконки.
5. **`emil-design-eng`** — тактильная физика Эмиля Ковальского, 12 локальных токен-шаблонов **Motion Primitives** (`scripts/add_template.py`), индекс из 97 паттернов **DesignBookmark Motion** (`scripts/designbookmark_motion.py`) и поиск открытых UI-звуков **Openverse** (`scripts/openverse_audio.py`).
6. **`animate`** — пошаговое проектирование переходов, кривых, прерываемости и рецепты анимаций (`RECIPES.md`).
7. **`antigravity-design-expert`** — пространственное стекло (`Liquid Glass`), фиксированный микро-шум фона и строгая защита форм, логики, роутинга и SEO `H1` при редизайне.

---

## Быстрые команды (Python 3.x без сторонних зависимостей)

```powershell
# 1. Сгенерировать дизайн-систему с нуля (Этап 1)
python "<плагин>\skills\ui-ux-pro-max\scripts\search.py" "<ниша и настроение>" --design-system --persist -p "<Project Name>" --output-dir "<проект>" --tokens css --variance 9 --motion 7 --density 3

# 2. Подключить локальные шаблоны Motion Primitives / SoundToggle
python "<плагин>\skills\emil-design-eng\scripts\add_template.py" --list
python "<плагин>\skills\emil-design-eng\scripts\add_template.py" --project "<проект>" animated-background transition-panel sliding-number sound-toggle

# 3. Оффлайн-поиск бесплатных виджетов DesignBookmark Motion
python "<плагин>\skills\emil-design-eng\scripts\designbookmark_motion.py" search "copy button" --free-only
python "<плагин>\skills\emil-design-eng\scripts\designbookmark_motion.py" fetch copy-button

# 4. Поиск и скачивание UI-звуков (Openverse CC0 / CC-BY)
python "<плагин>\skills\emil-design-eng\scripts\openverse_audio.py" search "ui click" --max-ms 2500
python "<плагин>\skills\emil-design-eng\scripts\openverse_audio.py" download "<uuid-или-url>" --out "<проект>\public\audio\click.mp3" --credits "<проект>\CREDITS.md"
```

---

## Структура репозитория

```text
ui-design-studio/
├── plugin.json                                      # Манифест плагина v3.0.0 и стартовые промпты
├── README.md                                        # Документация релиза v3.0.0
├── rules/
│   └── AGENTS.md                                    # Единый регламент (Этапы 1–3, Spec-Driven 3-Agent QA, анти-слоп)
└── skills/
    ├── spec-driven-ui-motion/                       # NEW v3.0: Spec Gate, 3 субагента (Devil's Advocate), Visual-First QA
    │   ├── SKILL.md
    │   └── references/
    │       ├── spec-template.md
    │       ├── agent-design-architect.md
    │       ├── agent-motion-engineer.md
    │       └── agent-qa-gatekeeper.md
    ├── volumetric-scene-craft/                      # NEW v3.0: 2.5D/CSS-3D фоны, текстуры, SVG-логотип, 3D-контролы и иконки
    │   ├── SKILL.md
    │   └── references/prompt-recipes.md
    ├── ui-ux-pro-max/                               # Генератор дизайн-систем, CSV-базы и search.py
    ├── design-taste-frontend/                       # Анти-слоп фильтр композиции и запретов AI Tells
    ├── emil-design-eng/                             # Физика Эмиля Ковальского, templates/, data/, scripts/
    ├── animate/                                     # Проектирование анимаций и RECIPES.md
    └── antigravity-design-expert/                   # Liquid Glass и защита логики редизайна
```

---

## Установка и обновление в Google Antigravity

**Первая установка (Windows PowerShell):**
```powershell
git clone https://github.com/TylerKks11/ui-design-studio.git "$env:USERPROFILE\.gemini\config\plugins\ui-design-studio"
```

**Первая установка (macOS / Linux):**
```bash
git clone https://github.com/TylerKks11/ui-design-studio.git "$HOME/.gemini/config/plugins/ui-design-studio"
```

**Обновление до `v3.0.0`:**
```bash
git -C "$HOME/.gemini/config/plugins/ui-design-studio" pull origin main
```

После установки/обновления плагин автоматически подхватывается Antigravity (**Plugins Manager** → `UI/UX Design Studio`).

---

## Примеры промптов для старта

- **Полный цикл с 3 субагентами и живыми скриншотами:**  
  `Спроектируй новый экран или интерфейс по циклу spec-driven-ui-motion (Critical-Gate с 3 субагентами и живым визуальным QA)`
- **Объёмная 2.5D/3D-сцена без текстового слопа:**  
  `Собери объёмный 2.5D/3D интерфейс с кастомным фоном, скульптурным логотипом и виджетами вместо текста (volumetric-scene-craft)`
- **Классический 3-этапный запуск с нуля:**  
  `Спроектируй сайт или дашборд на React + Tailwind + Motion Primitives строго в 3 этапа (9/7/3)`
- **Безопасный редизайн или импорт из Figma:**  
  `Сделай редизайн существующей страницы без изменения логики, форм и SEO-заголовков H1`

---

## Благодарности и первоисточники

- [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) — база знаний и генератор `MASTER.md` / токенов;
- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) — строгий фильтр `design-taste-frontend` против шаблонных паттернов ИИ;
- [emilkowalski/skills](https://github.com/emilkowalski/skills) — методология `emil-design-eng` и `animate`;
- [ibelick/motion-primitives](https://github.com/ibelick/motion-primitives) — основа для локальных React + Motion + Tailwind компонентов;
- [google-gemini/demolab](https://github.com/google-gemini/demolab) (`nano-banana-parallax`) — концепция многослойной 2.5D-глубины и контраст-гейта поверх фона;
- [celesteimnskirakira/paper-shadowbox](https://github.com/celesteimnskirakira/paper-shadowbox) — идея чистого CSS-3D лайтбокса со световыми треками;
- [maobao-ai/banana3-3d-poster](https://github.com/maobao-ai/banana3-3d-poster) — подход к скульптурной 3D-типографике;
- [BeatAPI/awesome-nano-banana-3-prompts](https://github.com/BeatAPI/awesome-nano-banana-3-prompts) — вдохновение для калиброванных промпт-рецептов материалов и слоёв;
- [DesignBookmark Motion](https://designbookmark.com/motion) — открытый каталог анимационных микро-виджетов;
- [Openverse Audio API](https://api.openverse.org) — открытая библиотека звуковых эффектов с поддержкой Creative Commons;
- Собрано и развивается: [@TylerKks11](https://github.com/TylerKks11).
