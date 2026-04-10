## Why

Текущие агенты `analyst` и `developer` жестко завязаны на OpenSpec-концепции (change, proposal, archive). Если пользователь хочет просто исследовать код и составить спецификацию вне OpenSpec — агенты для этого не предназначены. Аналогично, `openspec-full-pipeline` делает архивацию через analyst, хотя это чистая механика (mv директории, diff спецификаций).

## What Changes

- **analyst.md**: сделать универсальным аналитиком с двумя фазами (Understand / Formalize), активируемыми по задаче. Снять ограничение `edit: deny`, добавить явное ограничение: создавать файлы только по указанию пользователя.
- **developer.md**: сделать Step 4 (Implement Tasks) универсальным — задачи могут приходить из prompt (inline), из файла, или через OpenSpec-навык (если указан в prompt).
- **openspec-full-pipeline/SKILL.md**: инжектировать OpenSpec-навыки в prompt агентов. Архивацию выполнять напрямую (не через analyst), так как это механическая операция.

## Capabilities

### New Capabilities
- `generic-analyst-agent`: универсальный аналитик, не завязанный на конкретный workflow. Две фазы — Understand (исследование) и Formalize (создание документов) — активируются по задаче.
- `generic-developer-tasks`: универсальный механизм получения и реализации задач. Задачи могут поступать из разных источников: inline, из файла, или через внешний навык.
- `direct-archive-orchestration`: pipeline выполняет архивацию напрямую, без привлечения analyst.

### Modified Capabilities
- `analyst-agent`: **изменяется** — убрать жесткую привязку к OpenSpec, сделать фазы универсальными, снять edit: deny
- `developer-agent`: **изменяется** — сделать Step 4 (Implement Tasks) источник-agnostic
- `full-pipeline-orchestration`: **изменяется** — pipeline инжектит OpenSpec-навыки в prompt агентов, архивацию выполняет сам

## Impact

Изменения затрагивают только:
- `.opencode/agents/analyst.md`
- `.opencode/agents/developer.md`
- `.opencode/skills/openspec-full-pipeline/SKILL.md`

OpenSpec-навыки (`openspec-propose`, `openspec-apply-change`, `openspec-archive-change`, `openspec-explore`) остаются без изменений — их можно вызывать напрямую или через pipeline.

Агенты при использовании через pipeline сохраняют полную интеграцию с OpenSpec. При использовании напрямую (без pipeline) — работают как универсальные analyst/developer без привязки к OpenSpec.
