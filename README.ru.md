<p align="right"><a href="./README.md">English</a> · <strong>Русский</strong></p>

<p align="center">
  <a href="https://normahub.cc">
    <img src="https://raw.githubusercontent.com/normahub/.github/main/docs/images/logo.png" alt="Norma" width="96" />
  </a>
</p>

# NormaHub AI Code Review Action

[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-NormaHub_Code_Review-blue?style=flat-square&logo=github-actions)](https://github.com/marketplace/actions/normahub-ai-code-review)
[![GitHub Action](https://img.shields.io/badge/action-normahub%2Fcode--review--action-7B48E8?style=flat-square&logo=github)](https://github.com/normahub/code-review-action)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg?style=flat-square)](LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-zero-blue.svg?style=flat-square)](package.json)
[![Models](https://img.shields.io/badge/models-DeepSeek_|_Claude-6366f1.svg?style=flat-square)](https://normahub.cc/models)

GitHub Action для автоматического ревью Pull Request с помощью моделей [Norma API](https://normahub.cc) (`deepseek-v4.1-flash`, `claude-sonnet-5-5`).

## Возможности

Action забирает diff через GitHub API и проверяет изменения на уязвимости OWASP, утечки секретов, race conditions, неперехваченные ошибки в async, утечки ресурсов и логические регрессии. Lock-файлы (`pnpm-lock.yaml`, `package-lock.json`, `Cargo.lock`), сборочные артефакты (`dist/**`, `build/**`), медиа и vendor-каталоги исключаются автоматически.

При повторных пушах в тот же Pull Request бот обновляет существующий summary-комментарий без создания новых полотен текста и не дублирует уже опубликованные построчные замечания. Реализация написана на стандартном Node.js 18+ (`fetch`) без внешних зависимостей и не требует `npm install` в CI.

## Быстрый старт

Создайте `.github/workflows/ai-review.yml`:

```yaml
name: Norma AI Code Review

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - name: Run AI Code Review
        uses: normahub/code-review-action@v1
        with:
          normahub_api_key: ${{ secrets.NORMAHUB_API_KEY }}
          github_token: ${{ secrets.GITHUB_TOKEN }}
          model: 'deepseek-v4.1-flash'
```

Добавьте ключ `NORMAHUB_API_KEY` из кабинета [normahub.cc](https://normahub.cc/dashboard) в **Settings > Secrets and variables > Actions > Secrets**.

## Пример отчёта в Pull Request

```text
Norma Code Review: CHANGES REQUESTED (1 Critical, 1 Warning)

Summary
В обработчике авторизации обнаружена SQL-инъекция и утечка слушателя AbortController при завершении сетевого запроса.

Critical
- src/auth/login.ts (L42): SQL Injection
  Параметр username подставляется напрямую в SQL-запрос. Используйте параметризованный запрос ($1).

Warnings
- src/services/network.ts (L75): Resource Leak
  Обработчик abort не снимается после успешного завершения запроса.
```

## Поддержка PR из внешних форков

Для открытых репозиториев, принимающих Pull Request из сторонних форков, используйте событие `pull_request_target`, чтобы workflow мог читать секрет `NORMAHUB_API_KEY`:

```yaml
on:
  pull_request_target:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: normahub/code-review-action@v1
        with:
          normahub_api_key: ${{ secrets.NORMAHUB_API_KEY }}
```

Важно для безопасности: `pull_request_target` работает с правами базовой ветки и доступом к секретам. Не добавляйте в этот workflow `actions/checkout` с кодом из PR и не запускайте скрипты из форка. Action получает diff только по REST API GitHub.

## Ограничения GitHub API

GitHub не отдаёт diff более 300 изменённых файлов или 20 000 строк (`HTTP 406`). В этом случае Action публикует или обновляет комментарий о пропуске ревью и завершается со статусом 0, не ломая CI.

## Параметры (`inputs`)

| Параметр | Описание | Обязательный | По умолчанию |
| --- | --- | --- | --- |
| `normahub_api_key` | API-ключ Norma (`normahub.cc`) | Да | - |
| `github_token` | Токен для публикации и обновления комментариев | Нет | `github.token` |
| `model` | Идентификатор модели (`deepseek-v4.1-flash`, `claude-sonnet-5-5`) | Нет | `deepseek-v4.1-flash` |
| `max_diff_length` | Лимит символов diff до обрезки | Нет | `50000` |
| `ignore_patterns` | Дополнительные regex-паттерны исключения | Нет | `""` |
| `fail_on_critical` | Завершать шаг с ошибкой при critical findings (`true`/`false`) | Нет | `false` |
| `inline_comments` | Публиковать построчные замечания через Reviews API | Нет | `true` |

Необходимые права job: `contents: read` и `pull-requests: write`.

## Конфигурация в репозитории

Если в workflow есть `actions/checkout`, Action читает `.normahub-review.yml` или `.github/normahub-review.yml` (образец: [`.normahub-review.example.yml`](.normahub-review.example.yml)):

| Ключ | Описание | По умолчанию |
| --- | --- | --- |
| `language` | Язык текста ревью (`ru` или `en`) | `en` |
| `model` | Переопределяет `model` из workflow | - |
| `min_severity` | Минимальный уровень (`CRITICAL`, `WARNING`, `SUGGESTION`) | `SUGGESTION` |
| `custom_rules` | Дополнительный список правил команды | - |
| `ignore_patterns` | Регулярные выражения (не globs), например `^dist/` | - |

Некорректные regex пропускаются с предупреждением в логе. Если паттерн содержит запятую в квантификаторе `{2,3}`, разделяйте паттерны переносом строки.

## Поддерживаемые модели

| Модель | Назначение | Стоимость на Norma (за 1M токенов) |
| --- | --- | --- |
| `deepseek-v4.1-flash` | Основная модель для быстрого поиска багов и регрессий | `$0.018` input / `$0.050` output |
| `claude-sonnet-5-5` | Архитектурный и расширенный security-анализ | `$0.35` input / `$1.80` output |

## Лицензия

MIT License. См. [LICENSE](LICENSE).
