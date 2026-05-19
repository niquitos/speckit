---
name: "speckit-taskstoissues"
description: "Преобразовать существующие задачи в практичные GitHub-задачи, упорядоченные по зависимостям, для функции на основе доступных артефактов проектирования."
argument-hint: "Необязательный фильтр или метка для GitHub-задач"
compatibility: "Requires spec-kit project structure with .specify/ directory"
metadata:
  author: "github-spec-kit"
  source: "templates/commands/taskstoissues.md"
user-invocable: true
disable-model-invocation: false
---


## Ввод пользователя

```text
$ARGUMENTS
```

Вы **ОБЯЗАНЫ** учесть ввод пользователя перед продолжением (если он не пуст).

## Предварительные проверки

**Проверка хуков расширений (перед конвертацией задач в GitHub-задачи)**:
- Проверить, существует ли файл `.specify/extensions.yml` в корне проекта.
- Если существует, прочитать его и найти записи под ключом `hooks.before_taskstoissues`
- Если YAML не удаётся разобрать или он некорректен, пропустить проверку хуков молча и продолжить обычную работу
- Отфильтровать хуки, у которых `enabled` явно равно `false`. Считать хуки без поля `enabled` включёнными по умолчанию.
- Для каждого оставшегося хука **не** пытаться интерпретировать или вычислять выражения `condition`:
  - Если у хука нет поля `condition`, или оно равно null/пусто, считать хук исполняемым
  - Если хук определяет непустое `condition`, пропустить хук и оставить вычисление условия реализации HookExecutor
- При построении slash-команд из имён команд хуков заменять точки (`.`) на дефисы (`-`). Например, `speckit.git.commit` → `/speckit-git-commit`.
- Для каждого исполняемого хука вывести следующее в зависимости от флага `optional`:
  - **Необязательный хук** (`optional: true`):
    ```
    ## Extension Hooks

    **Optional Pre-Hook**: {extension}
    Command: `/{command}`
    Description: {description}

    Prompt: {prompt}
    To execute: `/{command}`
    ```
  - **Обязательный хук** (`optional: false`):
    ```
    ## Extension Hooks

    **Automatic Pre-Hook**: {extension}
    Executing: `/{command}`
    EXECUTE_COMMAND: {command}

    Дождаться результата выполнения команды хука перед переходом к Плану.
    ```
- Если хуки не зарегистрированы или `.specify/extensions.yml` не существует, пропустить молча

## План

1. Запустить `.specify/scripts/powershell/check-prerequisites.ps1 -Json -RequireTasks -IncludeTasks` из корня репозитория и разобрать FEATURE_DIR и список AVAILABLE_DOCS. Все пути должны быть абсолютными. Для одинарных кавычек в аргументах, таких как "I'm Groot", использовать синтаксис экранирования: например, 'I'\''m Groot' (или по возможности двойные кавычки: "I'm Groot").
1. Из выполненного скрипта извлечь путь к **задачам**.
1. Получить Git-remote, выполнив:

```bash
git config --get remote.origin.url
```

> [!CAUTION]
> ПЕРЕХОДИТЬ К СЛЕДУЮЩИМ ШАГАМ, ТОЛЬКО ЕСЛИ REMOTE ЯВЛЯЕТСЯ GITHUB URL

1. Для каждой задачи в списке использовать GitHub MCP-сервер для создания новой задачи в репозитории, соответствующем Git-remote.

> [!CAUTION]
> ПРИ НИКАКИХ ОБСТОЯТЕЛЬСТВАХ НЕ СОЗДАВАТЬ ЗАДАЧИ В РЕПОЗИТОРИЯХ, НЕ СООТВЕТСТВУЮЩИХ REMOTE URL

## Проверки после выполнения

**Проверка хуков расширений (после конвертации задач в GitHub-задачи)**:
Проверить, существует ли файл `.specify/extensions.yml` в корне проекта.
- Если существует, прочитать его и найти записи под ключом `hooks.after_taskstoissues`
- Если YAML не удаётся разобрать или он некорректен, пропустить проверку хуков молча и продолжить обычную работу
- Отфильтровать хуки, у которых `enabled` явно равно `false`. Считать хуки без поля `enabled` включёнными по умолчанию.
- Для каждого оставшегося хука **не** пытаться интерпретировать или вычислять выражения `condition`:
  - Если у хука нет поля `condition`, или оно равно null/пусто, считать хук исполняемым
  - Если хук определяет непустое `condition`, пропустить хук и оставить вычисление условия реализации HookExecutor
- При построении slash-команд из имён команд хуков заменять точки (`.`) на дефисы (`-`). Например, `speckit.git.commit` → `/speckit-git-commit`.
- Для каждого исполняемого хука вывести следующее в зависимости от флага `optional`:
  - **Необязательный хук** (`optional: true`):
    ```
    ## Extension Hooks

    **Optional Hook**: {extension}
    Command: `/{command}`
    Description: {description}

    Prompt: {prompt}
    To execute: `/{command}`
    ```
  - **Обязательный хук** (`optional: false`):
    ```
    ## Extension Hooks

    **Automatic Hook**: {extension}
    Executing: `/{command}`
    EXECUTE_COMMAND: {command}
    ```
- Если хуки не зарегистрированы или `.specify/extensions.yml` не существует, пропустить молча