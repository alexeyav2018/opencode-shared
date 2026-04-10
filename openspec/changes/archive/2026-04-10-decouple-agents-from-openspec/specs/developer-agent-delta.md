# Delta-спецификация: developer-agent

## Changes from Original

### Requirement: Определение субагента developer — ИЗМЕНЁН

**Старое поведение**: Description упоминает "implements OpenSpec tasks".

**Новое поведение**: Description универсальный — "implements tasks with build/test verification cycle".

### Requirement: Реализация задач — ИЗМЕНЕНА

**Старое поведение**: Step 4 жёстко указывает "activate the skill `openspec-apply-change`".

**Новое поведение**: Step 4 универсальный — "получи задачи из prompt, реализуй". Задачи могут прийти из разных источников.

#### Scenario: Получение задач из разных источников
- **WHEN** в prompt указан навык (например `openspec-apply-change`)
- **THEN** developer загружает навык через Skill tool и следует его инструкциям
- **WHEN** в prompt указан путь к файлу с задачами
- **THEN** developer читает файл, реализует задачи, отмечает выполненные
- **WHEN** задачи перечислены inline в prompt
- **THEN** developer реализует задачи последовательно, использует TodoWrite для трекинга

#### Scenario: Универсальный pause rule
- **WHEN** задача неясна или реализация выявляет проблему дизайна
- **THEN** developer останавливается и запрашивает clarification у пользователя
