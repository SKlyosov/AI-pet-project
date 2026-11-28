---
phase: "2"
slug: "ux-dizayn-vsego-produkta"
# status lifecycle: draft (seeded by plan-phase) → validated (set by validate-phase §6)
# audit-milestone §5.5 distinguishes NOT-VALIDATED (draft) from PARTIAL (validated + nyquist_compliant: false) (#2117)
status: draft
nyquist_compliant: false
wave_0_complete: false
created: "2026-11-28"
---

# Phase 2 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | Документ-верификация: findstr-гейты по якорным токенам DESIGN.md + diff-scope SC-5 (pytest-поверхности нет — код не трогается, SC-5) |
| **Config file** | none — существующие pytest/ruff/mypy конфиги не изменяются |
| **Quick run command** | `git diff --name-only \| findstr /V /C:docs/DESIGN.md` (exit 1 = только docs/DESIGN.md изменён) |
| **Full suite command** | `git diff --name-only 802063f...HEAD \| findstr /V /C:.planning/ \| findstr /V /C:docs/DESIGN.md` + чеклист SC-1…SC-5 (§9.2 DESIGN.md) |
| **Estimated runtime** | ~2 s |

---

## Sampling Rate

- **After every task commit:** diff-гейт SC-5 (quick run command) — exit 1
- **After every plan wave:** тот же diff-гейт + findstr-якоря заполненных разделов (Per-Task Map ниже)
- **Before `/gsd-verify-phase`:** полный чеклист SC-1…SC-5 по §9.2 DESIGN.md + финальный diff-гейт от 802063f
- **Max feedback latency:** ~2 s

---

## Per-Task Verification Map

| Task ID | Plan | Wave | Requirement | Threat Ref | Secure Behavior | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|------------|-----------------|-----------|-------------------|-------------|--------|
| 02-01-T1 | 01 | 1 | SC-1…SC-4 (каркас, токены, навигация) | T-2-SC | — | artifact | `findstr /C:space-4 docs\DESIGN.md && findstr /C:color-accent docs\DESIGN.md && findstr /C:tnum docs\DESIGN.md && findstr /C:prefers-color-scheme docs\DESIGN.md && findstr /C:flowchart docs\DESIGN.md && findstr /C:E-07 docs\DESIGN.md` (полный список якорей — 02-01-PLAN) | ❌ создаётся самой задачей | ⬜ pending |
| 02-01-T2 | 01 | 1 | SC-1 (D-16) | T-2-03 | Ошибки 404/403/429/500 без деталей стека | artifact | `findstr /C:E-16 docs\DESIGN.md && findstr /C:E-17 docs\DESIGN.md && findstr /C:E-18 docs\DESIGN.md && findstr /C:E-19 docs\DESIGN.md && findstr /C:404 docs\DESIGN.md` | ✅ (после 02-01-T1) | ⬜ pending |
| 02-02-T1 | 02 | 2 | SC-1 (AUTH/PROF) | T-2-02 | Единая ошибка входа без перечисления аккаунтов | artifact | `findstr /C:E-01 docs\DESIGN.md && findstr /C:E-06 docs\DESIGN.md && findstr /C:form.err-credentials docs\DESIGN.md` | ✅ | ⬜ pending |
| 02-02-T2 | 02 | 2 | SC-1 (PAGE/SRCH/MODR) | T-2-01 | PII вне HTML до явного POST (PROF-02) | artifact | `findstr /C:E-08 docs\DESIGN.md && findstr /C:E-10 docs\DESIGN.md && findstr /C:D-04 docs\DESIGN.md && findstr /C:PAGE-01 docs\DESIGN.md && findstr /C:SRCH-01 docs\DESIGN.md` | ✅ | ⬜ pending |
| 02-03-T1 | 03 | 3 | SC-1/SC-3 (LIST/PHOTO) | T-2-05 | Копия необратимости hard delete | artifact | `findstr /C:E-11 docs\DESIGN.md && findstr /C:E-13 docs\DESIGN.md && findstr /C:form.err-title-128 docs\DESIGN.md && findstr /C:PHOTO-01 docs\DESIGN.md && findstr /C:LIST-05 docs\DESIGN.md` | ✅ | ⬜ pending |
| 02-03-T2 | 03 | 3 | SC-1 (MSG) | T-2-04, T-2-06 | Анти-скам копия, 429-таймер, read-only снапшот | artifact | `findstr /C:E-14 docs\DESIGN.md && findstr /C:E-15 docs\DESIGN.md && findstr /C:MSG-DELETED docs\DESIGN.md && findstr /C:RATE-LIMIT docs\DESIGN.md && findstr /C:mail.confirm docs\DESIGN.md` | ✅ | ⬜ pending |
| 02-03-T3 | 03 | 3 | SC-2 | T-2-SC | — | artifact + manual | `findstr /C:scenario-registration-first-listing docs\DESIGN.md && findstr /C:scenario-search-contact docs\DESIGN.md && findstr /C:scenario-complaint-moderation docs\DESIGN.md && findstr /C:stateDiagram-v2 docs\DESIGN.md` + mermaid.live (см. Manual-Only) | ✅ | ⬜ pending |
| 02-04-T1 | 04 | 4 | SC-3 | T-2-02, T-2-06 | Строки матрицы: 429, блокировка, единая ошибка | artifact | `findstr /C:LIST-QUOTA docs\DESIGN.md && findstr /C:MSG-DELETED docs\DESIGN.md && findstr /C:BANNED docs\DESIGN.md && findstr /C:RATE-LIMIT docs\DESIGN.md && findstr /C:form.err-msg-512 docs\DESIGN.md` | ✅ | ⬜ pending |
| 02-04-T2 | 04 | 4 | SC-4 (D-11) | — | — | artifact | `findstr /C:nav.brand docs\DESIGN.md && findstr /C:common.cancel docs\DESIGN.md && findstr /C:form.err-desc-512 docs\DESIGN.md && findstr /C:mail.new-message docs\DESIGN.md` | ✅ | ⬜ pending |
| 02-05-T1 | 05 | 5 | SC-4 (D-08), D-13/D-15 | — | Django Admin без мокапов и кастомизаций | artifact | `findstr /C:AuditLog docs\DESIGN.md && findstr /C:is_banned docs\DESIGN.md && findstr /C:Report docs\DESIGN.md && findstr /C:1.4.3 docs\DESIGN.md && findstr /C:1.4.11 docs\DESIGN.md` | ✅ | ⬜ pending |
| 02-05-T2 | 05 | 5 | SC-1…SC-5 | T-2-SC | Финальный diff-гейт фазы | diff-scope | `findstr /C:AUTH-01 docs\DESIGN.md && findstr /C:ADMN-01 docs\DESIGN.md && findstr /C:MODR-04 docs\DESIGN.md && findstr /C:SC-5 docs\DESIGN.md` + `git diff --name-only 802063f...HEAD \| findstr /V /C:.planning/ \| findstr /V /C:docs/DESIGN.md` | ✅ | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

None — документная фаза: pytest-поверхность не создаётся (код заморожен до фазы 3, SC-5); существующая инфраструктура (git + findstr) покрывает все проверки фазы. Единственный целевой файл docs/DESIGN.md создаётся задачей 02-01-T1 (строка ❌ в карте выше — не Wave-0-зависимость, а сам артефакт).

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| Рендер 5 mermaid-диаграмм §4 | SC-2 | npx-пакет @mermaid-js/mermaid-cli — имя [ASSUMED] и установка запрещена T-2-SC; render-check бесплатен в mermaid.live | Вставить каждый блок ```mermaid в mermaid.live — рендер без красного бокса синтакс-ошибки; после коммита — GitHub preview показывает диаграммы, а не исходный код |
| Полнота трассировки 33 REQ → экраны | SC-1 | Содержательная проверка соответствия, не строковый гейт | §9.1 DESIGN.md: каждая группа REQ (AUTH/PROF/ADMN/LIST/PHOTO/PAGE/SRCH/MSG/MODR) имеет экран-носитель E-XX или секцию §7; REQ без носителя = красная строка |
| Итоговое ревью DESIGN.md | SC-1…SC-4 | Читаемость, дословность RU-копий и консистентность документа | Чтение DESIGN.md в git-диффе по чеклисту §9.2 (human-check задачи 02-05-T2); явное подтверждение пользователя закрывает фазу |

---

## Validation Sign-Off

- [ ] All tasks have `<automated>` verify or Wave 0 dependencies
- [ ] Sampling continuity: no 3 consecutive tasks without automated verify
- [ ] Wave 0 covers all MISSING references
- [ ] No watch-mode flags
- [ ] Feedback latency < {N}s
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** {pending / approved YYYY-MM-DD}
