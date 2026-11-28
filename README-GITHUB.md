# Как выложить ViralCut Shorts на GitHub

CI уже лежит в `.github/workflows/build.yml`. Важно: он должен быть **в корне
репозитория**, а не внутри другого проекта. Поэтому `apps/shorts16` выкладываем
как отдельный репозиторий.

## 1. Отдельный репозиторий

```bash
cd apps/shorts16

git init
git add .
git commit -m "ViralCut Shorts 1.7.0"
```

Создайте пустой репозиторий на GitHub (например, `viralcut-shorts`) и:

```bash
git remote add origin git@github.com:ВАШ_ЛОГИН/viralcut-shorts.git
git branch -M main
git push -u origin main
```

## 2. Тег — и CI соберёт три платформы

```bash
git tag v1.7.0
git push origin v1.7.0
```

GitHub Actions соберёт:

- `ViralCut-Shorts-1.7.0-macOS-arm64.zip`
- `ViralCut-Shorts-1.7.0-macOS-x86_64.zip`
- `ViralCut-Shorts-1.7.0-windows-x64.zip`

и приложит их к релизу `v1.7.0`. Артефакты также лежат во вкладке Actions.

## 3. Если Intel-раннер недоступен

В `.github/workflows/build.yml` у джобы `macos-intel` стоит
`runs-on: macos-15-intel`. Если GitHub скажет, что такого раннера нет,
замените на `macos-13` (Intel) или уберите джобу, пока Intel-сборка не нужна.

## 4. Что важно знать

- В CI Windows собирается **без Node/POT** (папка `desktop/vendor` не хранится
  в git). Локальные файлы работают; YouTube HD может уйти в SD. Для полного
  HD добавьте vendor-архив в репозиторий или шаг скачивания Node.
- Подпись ad-hoc, нотаризации нет. Для публичного релиза нужен Apple Developer
  и подпись Windows; сейчас это тестовые артефакты.
- Субтитры только русские: `language = "ru"` в `web/app.js` и
  `viralcut/pipeline.py`.
- Windows-архив, который уже лежит в `dist/`, собран из официальной 1.6 и
  пропатчен; CI-сборка из исходников — следующий, воспроизводимый вариант.
