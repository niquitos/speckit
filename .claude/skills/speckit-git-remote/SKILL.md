---
name: speckit-git-remote
description: Определить URL Git-remote для интеграции с GitHub
compatibility: Требуется структура проекта spec-kit с директорией .specify/
metadata:
  author: github-spec-kit
  source: git:commands/speckit.git.remote.md
---

# Определить URL Git-remote

Определить URL Git-remote для интеграции с сервисами GitHub (например, создание issues).

## Предварительные условия

- Проверьте доступность Git, выполнив `git rev-parse --is-inside-work-tree 2>/dev/null`
- Если Git недоступен, выведите предупреждение и верните пустой результат:
  ```
  [specify] Предупреждение: Git-репозиторий не обнаружен; невозможно определить URL remote
  ```

## Выполнение

Выполните следующую команду для получения URL remote:

```bash
git config --get remote.origin.url
```

## Вывод

Разберите URL remote и определите:

1. **Владелец репозитория**: Извлечь из URL (например, `github` из `https://github.com/github/spec-kit.git`)
2. **Имя репозитория**: Извлечь из URL (например, `spec-kit` из `https://github.com/github/spec-kit.git`)
3. **Это GitHub**: Указывает, указывает ли remote на репозиторий GitHub

Поддерживаемые форматы URL:
- HTTPS: `https://github.com/<owner>/<repo>.git`
- SSH: `git@github.com:<owner>/<repo>.git`

> [!ВНИМАНИЕ]
> Сообщайте о GitHub-репозитории ТОЛЬКО если URL remote действительно указывает на github.com.
> НЕ предполагайте, что remote — это GitHub, если формат URL не соответствует.

## Изящная деградация

Если Git не установлен, директория не является Git-репозиторием или remote не настроен:
- Вернуть пустой результат
- НЕ выдавать ошибку — другие рабочие процессы должны продолжаться без информации о Git remote