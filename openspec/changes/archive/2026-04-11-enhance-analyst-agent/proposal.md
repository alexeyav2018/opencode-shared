## Why

Субагент analyst имеет неявный доступ ко всем инструментам Serena (включая write и memory), не может задавать структурированные вопросы пользователю через `question` tool, и не имеет жёстких точек остановки между фазами. Это приводит к рискам безопасности (случайная запись через Serena), отсутствию интерактивности и неконтролируемому переходу между фазами.

## What Changes

- Ввести deny-by-default для всех Serena tools с явным allow только для read/navigation tools (`find_symbol`, `find_file`, `find_referencing_symbols`, `get_symbols_overview`, `search_for_pattern`, `list_dir`)
- Заблокировать Serena memory tools и onboarding tools на уровне permissions + продублировать запрет в промпте (belt-and-suspenders)
- Добавить `question: allow` в permissions analyst'а для поддержки structured questions
- Ввести обязательные checkpoint'ы через `question` tool: после Understand и после Formalize
- Расширить промпт-инструкции по использованию Serena read tools до полного списка из 6 инструментов

## Capabilities

### New Capabilities

_(нет новых capabilities — все изменения в рамках существующей спецификации analyst-agent)_

### Modified Capabilities

- `analyst-agent`: добавляются требования к permission model (deny-by-default для Serena), поддержке question tool, и обязательным checkpoint'ам между фазами

## Impact

- `.opencode/agents/analyst.md` — frontmatter permissions + промпт (основные изменения)
- `AGENTS.md` — обновление описания analyst в таблице subagent roles
- `openspec/specs/analyst-agent/spec.md` — delta spec с новыми requirements
