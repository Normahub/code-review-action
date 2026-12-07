<p align="right"><strong>English</strong> · <a href="./README.ru.md">Русский</a></p>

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

GitHub Action for Pull Request code reviews using
[Norma API](https://normahub.cc) (`deepseek-v4.1-flash`, `claude-sonnet-5-5`).

## How It Works

When a pull request opens or updates, `src/index.js` downloads the PR diff
over the GitHub REST API, drops lockfiles (`pnpm-lock.yaml`,
`package-lock.json`, `Cargo.lock`), build artifacts (`dist/**`, `build/**`),
media files, and vendor paths, and sends the remaining hunks to the configured
model. It targets security bugs (OWASP patterns, injections, hardcoded
secrets), race conditions, unhandled async rejections, resource leaks, and logic
regressions rather than formatting nitpicks.

If a review comment already exists from this action, follow-up runs edit the
summary comment in place and skip previously posted inline annotations so PR
threads stay compact. Everything runs directly on standard Node.js 18+ `fetch`
without `npm install` or external runtime dependencies.

## Quick Start

Add `.github/workflows/ai-review.yml`:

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

Store `NORMAHUB_API_KEY` from [normahub.cc](https://normahub.cc/dashboard)
under **Settings > Secrets and variables > Actions > Secrets**.

## Example Pull Request Verdict

```text
Norma Code Review: CHANGES REQUESTED (1 Critical, 1 Warning)

Summary
Potential SQL injection in the login handler and a leaked AbortController
event listener on resolved requests.

Critical
- src/auth/login.ts (L42): SQL Injection
  The username parameter is concatenated directly into an SQL query string.
  Use a parameterized query ($1).

Warnings
- src/services/network.ts (L75): Listener Leak
  The abort listener is never removed after request completion, accumulating
  handlers on the controller.
```

## Public Fork Pull Requests

For public repositories accepting PRs from external forks without repository
secret access, trigger on `pull_request_target` so the job can read
`NORMAHUB_API_KEY`:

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

Note on fork security: never combine `pull_request_target` with
`actions/checkout` on untrusted PR head refs or run scripts from the fork.
This action reads only the GitHub REST diff endpoint and does not execute
checked-out repository code.

## GitHub API Diff Limits

GitHub returns `HTTP 406` when a pull request exceeds 300 changed files or
20,000 diff lines. Instead of breaking CI, the action posts or updates a
comment noting that the diff exceeded GitHub API limits and exits cleanly
with code 0.

## Inputs

| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `normahub_api_key` | API key from Norma (`normahub.cc`) | Yes | - |
| `github_token` | Token used to post/update comments | No | `github.token` |
| `model` | Model ID (`deepseek-v4.1-flash`, `claude-sonnet-5-5`) | No | `deepseek-v4.1-flash` |
| `max_diff_length` | Max diff characters before truncation | No | `50000` |
| `ignore_patterns` | Comma/newline-separated regex list | No | `""` |
| `fail_on_critical` | Fail step when critical findings exist | No | `false` |
| `inline_comments` | Post inline PR comments via Reviews API | No | `true` |

Minimum job permissions: `contents: read` and `pull-requests: write`.

## Repository Configuration

If your workflow checks out the repository, the action loads
`.normahub-review.yml` or `.github/normahub-review.yml` (see
[`.normahub-review.example.yml`](.normahub-review.example.yml)):

| Key | Description | Default |
| --- | --- | --- |
| `language` | Review output language (`en` or `ru`) | `en` |
| `model` | Overrides workflow `model` input | - |
| `min_severity` | Minimum severity (`CRITICAL`, `WARNING`, `SUGGESTION`) | `SUGGESTION` |
| `custom_rules` | Additional repo rules appended to prompt | - |
| `ignore_patterns` | Regex patterns (not globs), e.g. `^dist/` | - |

Invalid regex entries are skipped with a warning log instead of failing the
run. Put patterns one per line if any pattern uses `{m,n}` comma quantifiers.

## Supported Models

| Model | Role | Norma Pricing (per 1M tokens) |
| --- | --- | --- |
| `deepseek-v4.1-flash` | Default for fast bug & regression scans | `$0.018` input / `$0.050` output |
| `claude-sonnet-5-5` | Architectural & security deep review | `$0.35` input / `$1.80` output |

## License

MIT License. See [LICENSE](LICENSE).
