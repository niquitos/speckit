---
name: speckit-git-initialize
description: Инициализировать Git-репозиторий с начальным коммитом
compatibility: Требуется структура проекта spec-kit с директорией .specify/
metadata:
  author: github-spec-kit
  source: git:commands/speckit.git.initialize.md
---

# Инициализировать Git-репозиторий

Инициализировать Git-репозиторий в текущей директории проекта, если он ещё не существует.

## Выполнение

Запустите соответствующий скрипт из корня проекта:

- **Bash**: `.specify/extensions/git/scripts/bash/initialize-repo.sh`
- **PowerShell**: `.specify/extensions/git/scripts/powershell/initialize-repo.ps1`

Если скрипты расширения не найдены, используйте резервный вариант:
- **Bash**: `git init && git add . && git commit -m "Initial commit from Specify template"`
- **PowerShell**: `git init; git add .; git commit -m "Initial commit from Specify template"`

Скрипт обрабатывает все проверки внутренне:
- Пропускает, если Git недоступен
- Пропускает, если уже находитесь внутри Git-репозитория
- Выполняет `git init`, `git add .` и `git commit` с начальным сообщением коммита

## Настройка

Замените скрипт, чтобы добавить специфичные для проекта шаги инициализации Git:
- Пользовательские шаблоны `.gitignore`
- Именование ветки по умолчанию (`git config init.defaultBranch`)
- Настройка Git LFS
- Установка Git-хуков
- Настройка подписи коммитов
- Инициализация Git Flow

## Вывод

При успехе:
- `✓ Git-репозиторий инициализирован`

## Изящная деградация

Если Git не установлен:
- Предупредить пользователя
- Пропустить инициализацию репозитория
- Проект продолжит работу без Git (спецификации всё равно могут создаваться в директории `specs/`)

Если Git установлен, но `git init`, `git add .` или `git commit` завершается ошибкой:
- Показать ошибку пользователю
- Остановить эту команду, а не продолжать с частично инициализированным репозиторием