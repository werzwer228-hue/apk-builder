# apk-builder

Сборщик APK для GigaChat Agent: берёт HTML-игру из `src/index.html` и собирает настоящий подписанный APK.

## Как работает

Приложение агента создаёт ветку `build-<timestamp>` с двумя файлами: `src/index.html` (игра) и `src/app.json` (название и package). Workflow `build-game.yml` собирает APK и кладёт артефакт `apk`.

## Запуск локально

```
git clone https://github.com/werzwer228-hue/apk-builder
```

Собрать без agent: положи игру в `src/index.html`, при необходимости поправь `src/app.json`, затем push в `main` через workflow_dispatch.
