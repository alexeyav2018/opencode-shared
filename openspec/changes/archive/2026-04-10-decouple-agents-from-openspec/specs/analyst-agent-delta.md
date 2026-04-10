# Delta-спецификация: analyst-agent

## Changes from Original

### Requirement: Определение субагента analyst — ИЗМЕНЁН

**Старое поведение**: Файл `.opencode/agents/analyst.md` с frontmatter `permission: edit: deny`.

**Новое поведение**: Frontmatter `permission: edit: allow`. Добавлено явное ограничение в системном промпте: ANALYST MAY создавать/редактировать файлы ТОЛЬКО когда это явно указано пользователем или оркестратором в prompt. Код проекта, конфиги, скрипты — только чтение.

#### Scenario: Файловые права аналитика
- **WHEN** пользователь даёт задание создать документ "спека.md" в папке docs/
- **THEN** analyst может создать/записать файл docs/спека.md
- **WHEN** analyst пытается изменить .env или src/code.js без явного указания
- **THEN** analyst воздерживается и сообщает что это запрещено

### Requirement: Роль аналитика — ИЗМЕНЕНА

**Старое поведение**: Три жёстких фазы — Explore → Propose → Archive. Каждая фаза завязана на OpenSpec.

**Новое поведение**: Две универсальных фазы — Understand и Formalize. Активация по задаче.

#### Scenario: Активация фаз по задаче
- **WHEN** задача содержит только исследование ("разберись в модуле X")
- **THEN** analyst активирует только фазу Understand
- **WHEN** задача содержит только документацию с известным контекстом ("напиши спеку для Y")
- **THEN** analyst активирует только фазу Formalize
- **WHEN** задача требует исследования и документирования
- **THEN** analyst проходит Understand → Formalize с подтверждением перехода

### Requirement: Навыки — ИЗМЕНЁН

**Старое поведение**: Analyst явно вызывает `openspec-propose`, `openspec-archive-change`.

**Новое поведение**: Analyst не содержит хардкода навыков. Если в prompt указан навык — загружает через Skill tool и следует инструкциям.

#### Scenario: Использование навыка из prompt
- **WHEN** в prompt явно указан навык "загрузи openspec-propose"
- **THEN** analyst использует Skill tool для загрузки и выполняет инструкции навыка
- **WHEN** в prompt нет указания на навык
- **THEN** analyst работает универсально (Understand/Formalize)

### Requirement: Роль аналитика — Archive — УДАЛЕНА

**Старое поведение**: Analyst выполняет архивацию через `openspec-archive-change` skill.

**Новое поведение**: Архивацию выполняет `openspec-full-pipeline` напрямую. Analyst не участвует в архивации.

#### Scenario: Архивация не через analyst
- **WHEN** pipeline завершает этап apply + verify
- **THEN** pipeline выполняет архивацию сам, без вызова analyst
