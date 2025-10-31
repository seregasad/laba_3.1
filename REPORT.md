# 🧾 REPORT — Практика 3: CI / DevSecOps

## Репозиторий и ветка
- Репозиторий: [https://github.com/Feluxa/laba_3](https://github.com/Feluxa/laba_3)
- Основная ветка: `main`

## CI и результаты
- Используется GitHub Actions
- Все 7 job прошли успешно ✅
  - pre-commit checks
  - Build and Test (Docker)
  - Gitleaks (Secrets)
  - Semgrep (SAST, OWASP Top 10)
  - Trivy FS (Dependencies)
  - Trivy Image (Container)
  - SBOM (CycloneDX)

Добавлены артефакты:
- `results.sarif` (Gitleaks)
- `semgrep.sarif`
- `trivy-fs.sarif`
- `trivy-image.sarif`
- `sbom.cdx.json`

## Скриншоты
- ✅ Скрин успешного CI
- ❌ (по желанию) Скрин неудачного запуска до исправления

## Branch Protection Rules
- Включено:
  - Require PR before merging
  - Require status checks to pass before merge
  - Restricted pushes to `main`

## Выводы
- CI/CD конвейер покрывает тестирование, безопасность и анализ зависимостей.
- Автоматические проверки предотвращают попадание секретов и уязвимостей.
- Trivy и Semgrep помогают контролировать качество кода и безопасность контейнера.
- SBOM фиксирует состав зависимостей для supply chain контроля.

## Что можно улучшить
- Добавить автоматический CodeQL анализ (Static analysis).
- Интегрировать уведомления в Telegram или Slack.
- Включить Code Scanning в GitHub для отображения SARIF в “Security → Code scanning alerts”.
✅ Обновление через UI суббота,  1 ноября 2025 г. 00:52:43 (+06)
