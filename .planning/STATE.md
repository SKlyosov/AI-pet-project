---
gsd_state_version: "1.0"
current_phase: 2
current_phase_name: UX — дизайн всего продукта
status: executing
stopped_at: Completed 02-05-PLAN.md (фаза 2 исполнена 5/5 — ожидает итогового ревью пользователя и /gsd-verify-work 2)
last_updated: "2026-11-29T21:55:00+04:00"
last_activity: 2026-11-29
last_activity_desc: Plan 02-05 executed — DESIGN.md §7 админ-процессы Django Admin, §8 финальный контраст-чеклист, §9 трассировка 33 REQ + чеклист приёмки; фаза 2 закрыта по объёму (5/5)
state_head: c9597f8
progress:
  total_phases: 12
  completed_phases: 1
  total_plans: 9
  completed_plans: 9
  percent: 9
---

# Project State

## Project Reference

See: .planning/PROJECT.md (updated 2026-11-23)

**Core value:** Объявление частного лица находят покупателя — оно не тонет среди коммерческих предложений.
**Current focus:** Phase 2 — UX — дизайн всего продукта

## Current Position

Phase: 2 (UX — дизайн всего продукта) — EXECUTING
Plan: 5 of 5 complete
Status: Executing Phase 2 (02-01, 02-02, 02-03, 02-04, 02-05 complete — фаза исполнена; открыто итоговое ревью пользователя по §9.2 DESIGN.md → /gsd-verify-work 2)
Last activity: 2026-11-29 — Plan 02-05 executed: §7 админ-процессы Django Admin, §8 финальный контраст-чеклист, §9 трассировка 33 REQ; финальный diff-гейт 802063f зелёный (SC-5)

Progress: [█░░░░░░░░░] 9%

## Performance Metrics

**Velocity:**
- Total plans completed: 9
- Average duration: —
- Total execution time: —

**By Phase:**

| Phase | Plans | Total | Avg/Plan |
|-------|-------|-------|----------|
| 1 | 4 | - | - |

**Recent Trend:**
- Last 5 plans: —
- Trend: —

*Updated after each plan completion*
**Per-Plan Metrics:**

| Plan | Duration | Tasks | Files |
|------|----------|-------|-------|
| Phase 01 P01 | 6min | 2 tasks | 8 files |
| Phase 01 P02 | 26min | 2 tasks | 23 files |
| Phase 01 P03 | 24min | 3 tasks | 23 files |
| Phase 01 P04 | 6min | 2 tasks | 2 files |
| Phase 02 P01 | 23min | 2 tasks | 1 file (docs/DESIGN.md) |
| Phase 02 P02 | 12min | 2 tasks | 1 file (docs/DESIGN.md) |
| Phase 02 P03 | 25min | 3 tasks | 1 file (docs/DESIGN.md) |
| Phase 02 P04 | 18min | 2 tasks | 1 file (docs/DESIGN.md) |
| Phase 02 P05 | 10min | 2 tasks | 1 file (docs/DESIGN.md) |

## Accumulated Context

### Decisions

Decisions are logged in PROJECT.md Key Decisions table.
Recent decisions affecting current work:

- Roadmap: порядок фаз следует research/SUMMARY.md (зависимости данных); фотографии перенесены до публичных страниц, чтобы страницы и поиск рендерили фото без ретрофита
- Roadmap: правило инвариантов — квота ≤10, hard delete и политика `ON DELETE SET NULL` + снапшот-поля закладываются в Phase 4 (владелец таблицы listings)
- Roadmap: Phase 1 — user gate выбора стека (ADR) до какого-либо scaffold (правило AGENTS.md)
- Roadmap: фазы 7 (поиск) и 8 (мессенджер) зависят от фазы 6 и могут исполняться параллельно (parallelization включён)
- [Phase 01]: 01-01: ADR-0001 fixes Variant B (Django 5.2 LTS + DRF, PostgreSQL 18, Redis 8) as the user's explicit choice; all 14 deps pinned ==, mypy held at 1.19.1 (django-stubs 5.2.9 range)
- [Phase 01]: 01-02: entrypoint.sh dual-purpose: migrate -> collectstatic -> exec gunicorn for normal start, exec "$@" when args passed — ENTRYPOINT-form entrypoint.sh ignores run-command args; the plan-prescribed `docker compose run --rm web pytest / migrate --check` would boot gunicorn instead of the command. The exec "$@" branch keeps the verbatim start sequence and makes one-off commands reachable through the single entrypoint.
- [Phase 01]: 01-02: /healthz registered both with and without trailing slash — Probe targets (curl in the verify chain, compose healthcheck urllib) request /healthz without a slash; with only healthz/ registered Django APPEND_SLASH answers 301 with an empty body, which fails the "curl prints ok" gate. The alias serves 200 JSON directly; the key_link pattern path("healthz/", healthz) is preserved.
- [Phase 01]: 01-02: compose host ports 127.0.0.1:15432/16379 and pgdata mounted at /var/lib/postgresql — Host-local PostgreSQL (PID 19092) and Redis (PID 35872) already bind 5432/6379 on this machine; user services were not touched, loopback-only posture (T-01-04) kept, in-network addressing (db:5432, cache:6379) unchanged. postgres:18+ images reject a direct /var/lib/postgresql/data mount and require the versioned layout at /var/lib/postgresql (docker-library/postgres PR #1259).
- [Phase 01]: 01-02: config/settings/base.py carries explicit DEBUG=False and ALLOWED_HOSTS=[] safe defaults — The plan pinned DEBUG/ALLOWED_HOSTS only for dev; explicit safe defaults in base follow the Django deployment checklist and ASVS V14 so a missing override can never silently enable debug.
- [Phase 01]: D-04 materialized: 7 domain apps are empty AppConfig scaffolds (no models.py/migrations) — module boundaries are fixed while cheap, before any domain tables exist — Pattern 3 research: boundaries get more expensive with every foreign table; Pattern 4: first migration needs no fake schema — accounts gets custom User in Phase 2 before user data exists (ADR-0001)
- [Phase 01]: docker compose run executes image-baked code, not the working tree — rebuild (docker compose build web) after code changes before re-running compose-run gates — Found when prod.py check hit ModuleNotFoundError on a freshly written module: the 01-02 image predated it; all Task gates were re-run green on the rebuilt image and the rule is documented in README/AGENTS.md
- [Phase 01]: SECURE_BROWSER_XSS_FILTER from the plan is not set: the setting was removed in Django 4.0 and is absent from Django 5.2 (verified against django.conf.global_settings); XSS mitigation for template phases is Content-Security-Policy — Setting an inert flag would fake a security control, violating the repo's verified-facts rule; removal fact and the CSP path are documented in config/settings/prod.py comments
- [Phase 01]: 01-04: CI workflow — один job с четырьмя поимёнными steps (ruff → mypy → makemigrations --check --dry-run → pytest) на services postgres:18+redis:8, least-privilege contents:read; DJANGO_SETTINGS_MODULE=config.settings.test закреплён в job env, чтобы manage.py-ступень drift-check шла через те же test-настройки, что pytest читает из pyproject; зелёность на GitHub фиксируется первым пушем ветки (/gsd-verify-work)
- [Phase 01]: 01-04: локальное зеркало CI зелёное без правок pyproject.toml — все четыре ступени (ruff/mypy/drift-check/pytest, 2 passed) exit 0 в docker compose run на конфигах 01-01; workflow не ссылается на неработающие команды
- [Phase 02]: 02-01: палитра DESIGN.md §1 — глубокий тёплый зелёный #2e6b4e (light) / #8fc7a9 (dark), text-on-accent #ffffff/#12291d; все контраст-пары вычислены по формуле WCAG 2.1 до записи в документ (≥4.5:1 текст / ≥3:1 границы в обеих темах, §8)
- [Phase 02]: 02-01: числа site.css вне 4px-шкалы маппятся правилом «ближайшее меньшее» с документированием в §1.7 (border-radius 10px→radius-2, margin 2.5rem→space-8); точные попадания — 1.5rem/2rem→space-6/space-8
- [Phase 02]: 02-01: строки-образцы §5 и сценарий A §4 используют финальную нумерацию инвентаря из планов 02-02/02-03 (E-11 создание, E-15 диалог) — RESEARCH-пример «E-10 Создание» устарел и не использован
- [Phase 02]: dispatch-state оркестратора (STATE.md позиция, _auto_chain_active=false) коммитится отдельным housekeeping-коммитом до первой задачи плана — иначе SC-5 diff-гейт красный на чужих изменениях baseline
- [Phase 02]: 02-02: REQ-нумерация карточек выверена по дословному REQUIREMENTS.md (подтверждение e-mail = AUTH-02, вход+сессия = AUTH-03, восстановление = AUTH-04) — в карточках плана нумерация была сдвинута на единицу; группа AUTH-01…05 покрыта полностью
- [Phase 02]: 02-02: анти-перебор распространён на регистрацию — занятый адрес даёт нейтральный E-01.err-email-conflict без подтверждения существования аккаунта (иначе перебор обходил бы T-2-02 через форму регистрации)
- [Phase 02]: 02-02: буква-аватар (D-01) — детерминированная первая буква имени на color-accent круге; поля «аватар» в PROF-01 нет, поверхность загрузки файлов не вводится; правило определено в E-06 и переиспользовано в E-08/E-09
- [Phase 02]: 02-02: E-09 без контактов — связь с продавцом всегда через E-07 (PII-контракт T-2-01 привязан к одному POST-действию); e-mail в профиле — только чтение (смена адреса вне v1); комментарий жалобы ≤512 — единый лимит текстовых полей
- [Phase 02]: 02-03: REQ-нумерация снова по дословному REQUIREMENTS.md — черновик = LIST-06 (в action плана «LIST-02», тот же нумерационный сдвиг, что в 02-02); E-12 = LIST-02/04/06, покрытие LIST-01…06 полное
- [Phase 02]: 02-03: диалог переживает hard delete (MSG-04) как заморозка — снапшот серым текстом без ссылки + бейдж MSG-DELETED + поле ввода заменяется E-15.readonly «Диалог только для чтения»; отправка запрещена сервером (дизайн-контракт фазы 10)
- [Phase 02]: 02-03: письма включены в словарь дословно (mail.confirm.*/mail.reset.*/mail.new-message.*), приветствие без имени — PII только для доставки и контекста; mail.reset нейтральный (T-2-02); для формы добавлен form.err-message-512 (Pitfall 4)
- [Phase 02]: 02-03: render-check 5 диаграмм §4 выполнен автоматизацией (Playwright → mermaid.live, SVG-подписи дословно, syntax error нет); GitHub-preview остаётся за человеком после одобрения push
- [Phase 02]: 02-04: §5 — полная матрица SC-3 (40 строк, 7 групп) с поведением «серверное действие + визуализация»; написаны строки, отложенные карточками «на план 02-04»: 429 входа/восстановления (новый form.err-429), сессия истекла → E-03 с возвратом (V3), пагинация вне диапазона, заблокированный продавец, дубликат жалобы
- [Phase 02]: 02-04: form.err-message-512 (02-03) переименован в form.err-msg-512 — точное имя из контракта словаря плана 02-04; одно имя на одну копию, без двойников
- [Phase 02]: 02-04: §6 тон (D-11) — эталоны LIST-QUOTA/MSG-DELETED; запрещённые обороты «В случае нарушения»/«Осуществите переход»/«Данные не соответствуют требованиям»; дословные лимиты 128/512/10 — контракт серверной валидации фаз 6/10; common.* глобальные ключи включены по прямому указанию плана (экранный ключ переопределяет общий)
- [Phase 02]: 02-04: письма — одноразовая ссылка обозначается маркером [одноразовая ссылка] (URL генерирует фаза 4), диалоговая — [ссылка на диалог] (фаза 10); слот-нотация {Ссылка} выведена из употребления
- [Phase 02]: 02-05: §7 — шесть таблиц «сценарий → модель/статус → переход» в терминах Django Admin (D-13/D-15): очередь Report (новый/в работе/отклонена/принята), скрытие Listing → «скрыто», блокировка User.is_banned, AuditLog-реестр, дерево Category.parent (циклы/удаление с активными), City (дубли/объединение с каноническим) — контракты фаз 5/11 без админ-мокапов и кастомизаций
- [Phase 02]: 02-05: скрытие модератором — обратимый статус (строка остаётся в БД), противопоставлен hard delete владельца (LIST-05); владелец видит бейдж HIDDEN в E-12 — ключ проведён через строку §5.7 → словарь §6.3 (правило «словарь — реестр использованного»)
- [Phase 02]: 02-05: §8 финальный — 12 пар обеих тем; все ratio 02-01 пересчитаны точно и подтверждены; добавлены danger/warning на surface-card (6.54/6.71, 5.93/8.08) — ошибки и предупреждения рендерятся на карточках форм; палитра §1.1 и чеклист согласованы
- [Phase 02]: 02-05: §9 — трассировка 33/33 без красных строк (ADMN-01/02 → §7.5/§7.6, MODR-02…04 → §7.2–7.4, LIST-03/05 делят E-13); финальный diff-гейт 802063f зелёный — за фазу тронуты только .planning/ и docs/DESIGN.md (SC-5, критерий 5); пуш/CI вне скоупа фазы

### Pending Todos

None yet.

### Blockers/Concerns

- [Resolved 2026-11-23]: ROADMAP перестроен на UX-first (12 фаз: 1 фундамент → 2 UX → 3 UI → 4–11 бэкенд → 12 запуск); Mode: mvp снят с фаз 1–3; запрет Python-правок до фазы 3 (UI) зашит в критерии фаз 2–3. Блокеров нет

## Deferred Items

| Category | Item | Status | Deferred At | Milestone |
|----------|------|--------|-------------|-----------|
| *(none)* | | | | |

## Session Continuity

Last session: 2026-11-29T21:55:00+04:00
Stopped at: Completed 02-05-PLAN.md — Phase 2 executed (5/5); открыто итоговое ревью пользователя по чеклисту §9.2 DESIGN.md, затем /gsd-verify-work 2
Resume file: None (next: ревью пользователя → /gsd-verify-work 2 → /gsd-plan-phase 3)
