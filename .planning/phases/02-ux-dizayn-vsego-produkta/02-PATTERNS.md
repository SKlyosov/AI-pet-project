# Phase 2: UX — дизайн всего продукта - Pattern Map

**Mapped:** 2026-11-28
**Files analyzed:** 3 (2 new: `docs/DESIGN.md`, `02-PLAN.md`; 1 modify: `02-VALIDATION.md` — template уже засеян)
**Analogs found:** 3 / 3 (для `02-PLAN.md`/`02-VALIDATION.md` — прямые аналоги фазы 1; для `docs/DESIGN.md` — формат-аналоги, design-спек в репо одна и станет seed'ом)

> **Фаза документационная (SC-5).** Ни один файл кода не создаётся и не изменяется; `templates/`, `static/`, `apps/`, `config/`, `scripts/` — read-only. Существующая разметка в этой карте — не цель правок, а **читаемый контракт**, который секции «Навигация/Каркас» DESIGN.md описывают и не должны противоречить.

> **Уточнение путей (важно для планировщика).** В брифе фазы аналоги названы как `apps/core/templates/base.html` и `apps/core/static/css/site.css` — фактически tracked-пути **корневые**: `templates/base.html`, `templates/home.html`, `static/css/site.css` (подтверждено `git ls-files` 2026-11-28; grep по `apps/**` шаблонов не находит). Все пути в этой карте — реальные tracked-пути (tracked-source gate пройден: `git ls-files` непустой для каждого названного файла, зеркал `.gsd/` нет).

> Skills-каталоги `.claude/skills/` и `.agents/skills/` в репо отсутствуют (проверено фазой 1, скан 2026-11-28 изменений не показал) — проектных правил сверх AGENTS.md нет.

## File Classification

| New/Modified File | Role | Data Flow | Closest Analog | Match Quality |
|-------------------|------|-----------|----------------|---------------|
| `docs/DESIGN.md` | documentation (design spec, единый источник UX) | reference (статический контент; не CRUD/код) | `.planning/phases/02-ux-dizayn-vsego-produkta/02-RESEARCH.md` — крупнейший структурированный RU-markdown репо (таблицы + mermaid + паттерны); `docs/PRD.md` — источник дословных формулировок; `01-CONTEXT.md` — формат трассировки D-XX | format-match (design-спек в репо ещё не существовала — сама станет seed'ом для фаз 3+) |
| `.planning/phases/02-ux-dizayn-vsego-produkta/02-PLAN.md` (создаст planner; возможно NN-сплит) | planning doc | — | `.planning/phases/01-fundament-vybor-steka-i-skelet-proekta/01-01-PLAN.md` … `01-04-PLAN.md` | exact (тот же формат/генератор) |
| `.planning/phases/02-ux-dizayn-vsego-produkta/02-VALIDATION.md` (template засеян, заполняется планами) | planning doc (validation contract) | — | `.planning/phases/01-fundament-vybor-steka-i-skelet-proekta/01-VALIDATION.md` | exact + оговорка: валидация здесь документная (см. Shared Pattern 3) |

Read-only источники для секций DESIGN.md (НЕ файлы фазы): `templates/base.html`, `templates/home.html`, `static/css/site.css`.

---

## Pattern Assignments

### `docs/DESIGN.md` (documentation, reference document)

**Analog:** `.planning/phases/02-ux-dizayn-vsego-produkta/02-RESEARCH.md` (формат и mermaid), `docs/PRD.md` (формулировки), `.planning/phases/01-fundament-vybor-steka-i-skelet-proekta/01-CONTEXT.md` (трассировка), `docs/adr/0001-choice-of-stack.md` (прецедент фиксированного скелета), `README.md` (RU-конвенции).

**Прецедент «фиксированный скелет разделов»** (`docs/adr/0001-choice-of-stack.md` строки 1-7):
```markdown
# ADR-0001: Choice of Technology Stack

## Status

Accepted — 2026-11-18

## Context
```
Документы-источники в этом репо стро́ятся на фиксированном скелете заголовков (ADR: Status/Context/Decision/Alternatives/Consequences). DESIGN.md принимает тот же приём: 9-секционный скелет из RESEARCH (обзор → токены → навигация → инвентарь E-01…E-NN → карты переходов → матрица состояний → словарь копий → админ-процессы → контраст-чеклист), рекомендованный состав — `02-RESEARCH.md` строки 178-202 («Recommended Project Structure»).

**Mermaid-паттерн — единственный in-repo пример** (`02-RESEARCH.md` строки 151-169; это единственный блок mermaid во всём tracked-дереве — де-факто house style):
````markdown
```mermaid
flowchart TD
    PRD["docs/PRD.md (роли, поля, лимиты)"] --> REQ[".planning/REQUIREMENTS.md (33 REQ v1)"]
    REQ --> D["DESIGN.md — фаза 2"]
    CTX["02-CONTEXT.md D-01..D-16"] --> D
```
````
Обратите внимание на house-конвенции этого примера: направление `TD`, все русские подписи узлов в двойных кавычках, метки на стрелках через `-->|"текст"|`. Верифицированные правила синтаксиса — `02-RESEARCH.md` строки 247-254 (кавычки для пробелов/скобок/юникода; ловушка lowercase `end`; консервативное подмножество без `@{ shape }` и фронтматтера — Pitfall 2, строки 352-356). Готовые шаблоны диаграмм для §4: flowchart сценария A — строки 256-267, `stateDiagram-v2` жизненного цикла с note — строки 269-281.

**Таблицы данных** (формат, который повторять дословно):
- Матрица состояний §5 — `02-RESEARCH.md` строки 408-413:
```markdown
| Экран | Состояние | Поведение | Копия (ключ) | Токены |
|-------|-----------|-----------|--------------|--------|
| E-10 Создание объявления | Квота исчерпана (10 активных) | Форма перерисовывается с ошибкой над кнопкой; публикация блокируется сервером | LIST-QUOTA: «Активных объявлений уже 10 — снимите одно, чтобы опубликовать новое» | color-danger bg, font-caption |
```
- Контраст-чеклист §8 — `02-RESEARCH.md` строки 421-425 (пары токенов × light/dark ratio × порог × статус).
- Токен-таблицы §1 — `02-RESEARCH.md` строки 289-317 (spacing с шагом 4px; цветовые токены с колонками Light/Dark/WCAG-роль; типографика Inter с `font-variant-numeric: tabular-nums`).

**Карточка экрана — повторяющийся шаблон инвентаря** (`02-RESEARCH.md` строки 211-240, Pattern 1):
```markdown
### E-07 · Страница объявления
**Роль доступа:** аноним + пользователь
**Назначение:** просмотр объявления, точка входа в контакт с продавцом
**SEO-URL:** /город/категория/заголовок-slug (REQ PAGE-01)

**Зоны (ASCII, мобильный <640):**
┌──────────────────────────┐
│ ← Назад            ⋯    │  ← шапка: назад, меню (жалоба)
...
**Состояния:** см. матрица §5 ...
**Копии:** словарь §6 (ключи E-07.*)
**Переходы:** карта §4, сценарий B
```
Каждая карточка ссылается на REQ-ID и ключи словаря — формат трассировки взят из `01-CONTEXT.md` строки 17-19 (D-XX с полужирным ID, обоснованием и `**Reversibility:**`), а обратная трассировка 33 REQ → экраны — таблица `02-RESEARCH.md` строки 428-442.

**Дословность лимитов** (`docs/PRD.md` строки 38-44 — единственный источник формулировок, цитировать дословно):
```markdown
# Нефункциональные требования:
- количество пользователей до 1 миллиона
- заголовок товара / услуги не более 128 символов
- описание товара / услуги не более 512 символов
- размер сообщения не более 512 символов
- каждый пользователь может одновременно опубликовать не более 10 объявлений
- после снятия с публикации объявления удаляются из базы данных
```
(Pitfall 4, `02-RESEARCH.md` строки 364-368: тексты ошибок обязаны называть лимит — «Заголовок — не более 128 символов»; предупреждение — в словаре нет строк с «128»/«512»/«10».)

**RU-конвенции документов** (`README.md` — заголовки-секции, fenced-блоки для команд, относительные ссылки вида строки 14: `[docs/adr/0001-choice-of-stack.md](docs/adr/0001-choice-of-stack.md)`). Расположение `docs/DESIGN.md` соответствует составу `docs/`: только продуктовые .md (`docs/PRD.md`, `docs/adr/0001`) — рядом с PRD, как рекомендует Open Question 1 RESEARCH (строки 472-475).

**Каркас разметки, который DESIGN.md описывает, но не ломает** (`templates/base.html` строки 1-15, полный файл):
```html
<!DOCTYPE html>
{% load static %}
<html lang="ru">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{% block title %}Частные объявления{% endblock %}</title>
    <link rel="stylesheet" href="{% static 'css/site.css' %}">
</head>
<body>
    <div class="container">
        {% block content %}{% endblock %}
    </div>
</body>
</html>
```
Факты для секций «Навигация/Каркас» DESIGN.md (02-CONTEXT.md:71 — «шапка → контент → подвал» ложится на блоки `title`/`content`):
- `lang="ru"`, viewport `initial-scale=1` уже есть — mobile-first метатеги не проектируются заново, они уже в каркасе.
- `.container` — единственная обёртка контента; DESIGN.md §2 должен определить, как нижняя таб-панель (D-07) и шапка десктопа встраиваются относительно `.container`, не требуя правок каркаса в фазе 2.
- `templates/home.html` строки 1-13: паттерн наследования `{% extends "base.html" %}` + переопределение `title`/`content` — модель «страница = extends + block», на которую ссылаться при описании структуры экранов.
- Строка 7 `base.html`: `Частные объявления` — **первая реальная RU-микрокопия проекта**; DESIGN.md §6 должен поглотить её в словарь (например, ключ `nav.brand`), чтобы текст не расползся.
- `templates/home.html:11` содержит устаревшую пометку «(суперпользователь появится в Phase 2)» — нумерация фаз изменилась при UX-first перестройке ROADMAP; DESIGN.md не должен опираться на эту строку (правка самой строки — не задача фазы 2, SC-5).

**Числа, которые фаза 3 заменит токенами** (`static/css/site.css` строки 1-20, полный файл):
```css
/* Минимум для скелета: системный шрифт, центрированный контейнер, отступы. */
html {
    font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
    line-height: 1.5;
}

body {
    margin: 0;
    background-color: #f4f4f5;
    color: #18181b;
}

.container {
    max-width: 720px;
    margin: 2.5rem auto;
    padding: 1.5rem 2rem;
    background-color: #ffffff;
    border-radius: 10px;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
}
```
DESIGN.md §1 обязан выписать замены этих захардкоженных значений в терминах токенов D-12: `#f4f4f5`→`color-surface`, `#18181b`→`color-text`, `#ffffff`→`color-surface-card`, `system-ui, …`→`Inter, system-ui, …` (D-03: Inter первым, фолбэк сохраняется), `border-radius: 10px`→ближайшее имя из шкалы радиусов, тень → имя из шкалы теней, `line-height: 1.5` → типо-шкала `font-body 16/24`. Это связь «сегодняшние числа → токены» (фаза 3 переносит в CSS-переменные без придумывания), но сами `site.css`/`base.html` в фазе 2 не правятся.

---

### `.planning/phases/02-ux-dizayn-vsego-produkta/02-PLAN.md` (planning doc)

**Analog:** `.planning/phases/01-fundament-vybor-steka-i-skelet-proekta/01-01-PLAN.md` строки 1-60.

**Frontmatter-паттерн** (строки 1-24):
```yaml
---
phase: 01-fundament-vybor-steka-i-skelet-proekta
plan: 01
type: execute
wave: 1
depends_on: []
files_modified:
  - docs/adr/0001-choice-of-stack.md
  ...
autonomous: true
requirements:
  - SC-1
estimate:
  tokens: 22000
  raw_tokens: 22000
  tasks: 2
  confidence: low

must_haves:
  truths:
    - "..."
  artifacts:
    - path: "..."
      provides: "..."
      contains: "..."
  key_links:
    - from: "..."
      to: "..."
      via: "..."
      pattern: "..."
```
Специфика фазы 2: `files_modified` содержит только `docs/DESIGN.md` (+ planning-артефакты); `requirements:` — SC-1…SC-5 из ROADMAP (`Requirements: None`, см. 02-RESEARCH.md строки 58-67). `must_haves.truths` формулируются проверяемо — по образцу «В репозитории лежит docs/adr/… со статусом Accepted…» (01-01-PLAN.md:27).

---

### `.planning/phases/02-ux-dizayn-vsego-produkta/02-VALIDATION.md` (planning doc, template уже засеян)

**Analog:** `.planning/phases/01-fundament-vybor-steka-i-skelet-proekta/01-VALIDATION.md` строки 37-51 — таблица Per-Task Verification Map:
```markdown
| Task ID | Plan | Wave | Requirement | Threat Ref | Secure Behavior | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|------------|-----------------|-----------|-------------------|-------------|--------|
| 01-01-T1 | 01-01 | 1 | SC-1 | — | — | artifact | `findstr /C:Consequences docs\adr\0001-choice-of-stack.md` | ❌ Wave 0 | ⬜ |
```
Оговорка для фазы 2: исполняемой pytest-поверхности нет — колонки «Automated Command» заполняются документными гейтами из Validation Architecture RESEARCH (строки 505-522): `git diff --name-only <base>...HEAD` для SC-5, `findstr`-проверки наличия чисел/разделов в DESIGN.md для SC-1/3/4, mermaid.live для SC-2. Типы проверок — `artifact`/manual, не integration.

---

## Shared Patterns

### 1. Дословные лимиты в тексте (RU)
**Source:** `docs/PRD.md:38-44` (+ `.planning/PROJECT.md:49-52`)
**Apply to:** матрица состояний §5, словарь копий §6, карточки форм публикации.
```markdown
- заголовок товара / услуги не более 128 символов
- описание товара / услуги не более 512 символов
- размер сообщения не более 512 символов
- каждый пользователь может одновременно опубликовать не более 10 объявлений
- после снятия с публикации объявления удаляются из базы данных
```
Числа 128/512/10 и hard delete — дословно; paraphrase = Pitfall 4.

### 2. Mermaid — консервативное подмножество
**Source:** `02-RESEARCH.md:151-169` (house example), `:247-254` (правила), `:256-281` (шаблоны flowchart/stateDiagram-v2)
**Apply to:** §4 карт переходов (сценарии SC-2: регистрация→e-mail→первое объявление; поиск→контакт; жалоба→модерация).
```text
flowchart TD;  A["Русский текст (в кавычках)"] -->|"POST, успех"| B
stateDiagram-v2 + direction TB + [*] + note right of X
Запрещено: lowercase «end», @{ shape: … }, фронтматтер config
```
Каждая диаграмма проверяется в mermaid.live до коммита (validation: SC-2 render check).

### 3. Diff-scope гейт SC-5
**Source:** `02-RESEARCH.md:510,516` (`git diff --name-only <base>...HEAD` — только .md/.planning)
**Apply to:** каждая задача каждого плана; анти-признак — формулировка «обновить шаблон для консистентности с DESIGN» (Pitfall 10, строки 399-402).

### 4. Трассировка D-XX / REQ → разделы DESIGN.md
**Source:** формат `01-CONTEXT.md:17-19` (`**D-XX:**` + обоснование + Reversibility) + таблица покрытия `02-RESEARCH.md:428-442`
**Apply to:** инвентарь E-XX (каждая карточка → REQ-ID), секции токенов (→ D-12), админ-процессы (→ D-13/D-15 и D-02 ф.1). Обратная трассировка 33 REQ → экраны обязательна перед закрытием фазы (Pitfall 5).

### 5. Существующая разметка — зона запрета правок
**Source:** `templates/base.html:1-15`, `templates/home.html:1-13`, `static/css/site.css:1-20`
**Apply to:** все планы фазы. DESIGN.md описывает каркас (`.container`, блоки `title`/`content`, подключение `css/site.css`) как контракт для фазы 3; маршруты `/`, `/healthz/`, `/admin/` живут (02-CONTEXT.md:80). Поглотить в словарь §6 единственную существующую копию — заголовок «Частные объявления» (base.html:7).

---

## No Analog Found

| Файл/секция | Role | Data Flow | Reason |
|-------------|------|-----------|--------|
| Секции компонентов DESIGN.md (карточка объявления, нижняя таб-панель, формы, лента) | design spec | — | В репо ровно 2 шаблона (`base.html`, `home.html` — страница-счётчик) и 0 компонентов; источник паттернов — только Pattern 1-3 из `02-RESEARCH.md` |
| Словарь RU-микрокопий §6 + секция тона | documentation | — | Единственная существующая RU-копия — `<title>` в base.html:7; словарь D-11 создаётся с нуля |
| Матрица состояний §5 | documentation | — | Первая в проекте; формат наследует таблицу `02-RESEARCH.md:408-413` |
| Контраст-чеклист §8 | documentation | — | Первая таблица вычисленных ratio в репо; формат `02-RESEARCH.md:421-425`, пороги WCAG из `02-RESEARCH.md` Standard Stack |
| Админ-процессы §7 | documentation | — | Django Admin в коде ещё не настроен (приложение `accounts` — заглушка); секция — таблицы «сценарий → модель/статус → переход» без ASCII-мокапов (Pitfall 9) |

Эти пробелы ожидаемы и честны: как и в фазе 1, каждый документ-артефакт фазы — seed собственного паттерна; заполнение идёт из RESEARCH (Pitfall-гейты, Patterns 1-3, пороги WCAG), не из кода.

## Metadata

**Analog search scope:** `docs/`, `templates/`, `static/`, корень (`README.md`), `.planning/` (PROJECT/REQUIREMENTS/ROADMAP), `.planning/phases/01-*` и `02-*`, `.planning/research/`
**Files scanned:** ~30 tracked-файлов (`git ls-files` по перечисленным областям); прочитано 11 (02-CONTEXT, 02-RESEARCH целиком, PRD, README, 01-CONTEXT, ADR-0001, base.html, home.html, site.css, 01-PATTERNS, 01-VALIDATION, 01-01-PLAN)
**Tracked-source gate:** все названные пути проверены `git ls-files` 2026-11-28 — непустые, зеркал нет; пути из брифа `apps/core/templates/…`/`apps/core/static/…` исправлены на реальные корневые `templates/…`/`static/…`
**Pattern extraction date:** 2026-11-28
