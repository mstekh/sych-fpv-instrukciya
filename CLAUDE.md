# CLAUDE.md

**Read `AGENTS.md` first and follow it.** It holds the mandatory rules for this repository
(remote is the source of truth, fetch before any edit, single-writer lock, checkpoints,
commit + push + verify at the end of every session). Its rules take precedence over
anything below.

Then read `docs/PROJECT_STATE.md` and the newest entries in `docs/WORKLOG.md`.

Start a session with `PROJECT_GUARD_AGENT=claude python3 tools/project_guard.py start`
and end it with `python3 tools/project_guard.py finish -m "<summary>"`.

<!-- large-files-drive-rule -->
## Великі файли → Google Drive (правило власника, 2026-12-31)

Файли ≥ 5 МБ, яких немає в git (ігноровані чи незакомічені, не відновлюються збіркою), дублюються на Google Drive:
`GitHub Project/sych-fpv-instrukciya/large-files/<шлях від кореня репо>`. Перелік — `LARGE-FILES.md`. Інструмент і повні правила —
`mstekh/claude-instructions`: `tools/large_files.py`, розділ «Великі файли» в `CLAUDE.md`. Секрети й клієнтські документи
не вантажити; на Диску нічого не видаляти. Створив чи змінив великий файл — долий на Диск у тій самій сесії.
