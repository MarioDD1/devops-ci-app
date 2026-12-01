# devops-ci-app

Учебное Flask-приложение для практической работы №10.

Конвейер: Pylint → pytest → Docker build → smoke-test → GHCR.

- Проверка приложения: `/health`
- Образ: `ghcr.io/mariodd1/devops-ci-app`
- Workflow: `.github/workflows/ci.yml`

В Pull Request выполняются проверки. Публикация запускается при push в main.
