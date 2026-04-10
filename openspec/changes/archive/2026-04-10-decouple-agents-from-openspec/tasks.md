## 1. Modify analyst.md

- [x] 1.1 Изменить frontmatter: `permission.edit: deny` → `permission.edit: allow`
- [x] 1.2 Переписать description: убрать "OpenSpec proposals, archives", добавить "explores problems, investigates code, creates specification documents"
- [x] 1.3 Добавить секцию "File Restrictions" в системный промпт: создавать/редактировать файлы ТОЛЬКО по явному указанию пользователя или оркестратора; код проекта — только чтение
- [x] 1.4 Заменить три жёстких фазы (Explore/Propose/Archive) на две универсальных: Understand и Formalize с активацией по задаче
- [x] 1.5 Добавить описание фазы Understand: исследование кода, диалог, визуализация, вопросы, surface risks
- [x] 1.6 Добавить описание фазы Formalize: создание документов в формате и расположении по указанию
- [x] 1.7 Убрать все явные упоминания OpenSpec из analyst.md (propose phase, archive phase)
- [x] 1.8 Сохранить Memory Bank protocol без изменений

## 2. Modify developer.md

- [x] 2.1 Изменить description: убрать "implements OpenSpec tasks", заменить на "implements tasks with build/test verification cycle"
- [x] 2.2 Переписать Step 4 (Implement Tasks): 
  - Задачи могут прийти из prompt (inline), из файла (путь указан), или через навык (если указан)
  - Если указан навык — загрузить через Skill tool и следовать инструкциям
  - Если задачи в файле с чекбоксами — отмечать выполненные
  - Если задачи inline — использовать TodoWrite для трекинга
- [x] 2.3 Оставить остальные шаги (1-3, 5-7) без изменений

## 3. Modify openspec-full-pipeline/SKILL.md

- [x] 3.1 Переписать Step 1 prompt для analyst:
  - Указание загрузить навык `openspec-explore` для этапа Explore
  - После подтверждения пользователя — указание загрузить навык `openspec-propose` для этапа Propose
  - Разъяснить что файлы в `openspec/` — разрешённые
- [x] 3.2 Переписать Step 2 prompt для developer: добавить указание загрузить навык `openspec-apply-change` для change `{name}`, реализовать все задачи
- [x] 3.3 Переписать Step 3 (архивация):
  - Убрать вызов analyst subagent
  - Добавить прямые шаги: openspec status → warnings → delta specs check → mv → report
  - Использовать bash команды для mv директории
