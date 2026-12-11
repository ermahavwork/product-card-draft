# Версии языков и библиотек

> Файл генерирует `~/ai-ops/scripts/repo-versions-md.py` и обновляет автоматически, руками не правится.
> Дата: 2026-12-11. Версия — установленная (venv, node_modules), иначе зафиксированная (uv.lock,
> package-lock.json, go.mod), иначе указанная в манифесте.

**Языки и фреймворки:** Python 3.15 · TypeScript 6 · Angular 22 · Django 6 · Docker

## Рантаймы

| Где | Что | Версия | Источник |
|---|---|---|---|
| `.` | Python (требование) | >=3.11 | pyproject.toml |
| `.` | Python | 3.15.3 | venv .venv |
| `Dockerfile` | образ | python:3.15-slim | FROM |

## Библиотеки верхнего уровня

### `.` (Python)

| Пакет | Версия | Источник |
|---|---|---|
| django | 6.1.4 | venv |
| whitenoise | 6.12.0 | venv |
| httpx | 0.29.0 | venv |
| python-dotenv | 1.2.4 | venv |
| pytest | 9.2.0 | venv |

### `frontend` (Node)

| Пакет | Версия | Источник |
|---|---|---|
| @angular/common | 22.3.3 | node_modules |
| @angular/compiler | 22.3.3 | node_modules |
| @angular/core | 22.3.3 | node_modules |
| @angular/forms | 22.3.3 | node_modules |
| @angular/platform-browser | 22.3.3 | node_modules |
| rxjs | 7.8.2 | node_modules |
| tslib | 2.9.1 | node_modules |
| @angular/build | 22.3.1 | node_modules |
| @angular/cli | 22.3.1 | node_modules |
| @angular/compiler-cli | 22.3.3 | node_modules |
| @types/jasmine | 7.0.0 | node_modules |
| istanbul-lib-instrument | 6.0.3 | node_modules |
| jasmine-core | 7.0.2 | node_modules |
| karma | 6.4.4 | node_modules |
| karma-chrome-launcher | 3.2.0 | node_modules |
| karma-jasmine | 5.1.0 | node_modules |
| typescript | 6.0.3 | node_modules |
