# Спецификация OpenSpec workflow (delta)

## MODIFIED Requirements

### Requirement: Жизненный цикл изменений
OpenSpec workflow SHALL поддерживать полный жизненный цикл изменений через 4 фазы: explore (исследование) -> propose (предложение) -> apply (реализация) -> archive (архивирование). Дополнительно SHALL быть доступна мета-фаза `full`, оркестрирующая все 4 фазы через единую команду с использованием специализированных субагентов.

#### Scenario: Последовательность фаз
- **WHEN** разработчик начинает работу над новой функциональностью
- **THEN** он MUST пройти фазы в порядке: explore (опционально) -> propose (обязательно) -> apply (обязательно) -> archive (обязательно)

#### Scenario: Полный автоматический pipeline
- **WHEN** разработчик запускает `/opsx-full`
- **THEN** оркестратор последовательно проводит все 4 фазы через специализированных субагентов: analyst (explore + propose) → developer (apply) → analyst (archive)

## ADDED Requirements

### Requirement: Команда full
Команда `/opsx-full` SHALL активировать полный pipeline доработки через единую точку входа, оркестрируя фазы explore, propose, apply и archive через специализированных субагентов analyst и developer.

#### Scenario: Полный цикл через одну команду
- **WHEN** пользователь запускает `/opsx-full "описание задачи"`
- **THEN** последовательно активируются: (1) analyst для интерактивного explore + propose, (2) developer для автономного apply с verify-циклом, (3) analyst для archive

### Requirement: Slash-команда и skill для фазы full
Фаза full SHALL быть доступна как slash-команда `.opencode/command/opsx-full.md` и как skill `.opencode/skills/openspec-full-pipeline/SKILL.md`.

#### Scenario: Доступность команды full
- **WHEN** пользователь открывает проект в OpenCode
- **THEN** доступны 5 команд: `/opsx-explore`, `/opsx-propose`, `/opsx-apply`, `/opsx-archive`, `/opsx-full`
