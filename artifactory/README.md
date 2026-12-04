# Лабораторная работа по JFrog Artifactory

[К списку работ](../README.md)

В локальном репозитории `myapp-local` опубликованы две версии тестового приложения. В отчёте показаны загрузка и скачивание архива, сверка SHA-256 и поиск по пути через AQL.

## Запуск и настройка

| № | Задание | Что смотреть | Скриншот |
| --- | --- | --- | --- |
| 01 | Запуск Artifactory | Состояние контейнеров Artifactory и PostgreSQL в `docker compose ps` | [Открыть](screenshots/task01-run.png) |
| 02 | Проверка готовности | Ответ Router со статусом `HEALTHY`. Повторная проверка Router и веб-интерфейса вернула HTTP `200`. | [Открыть](screenshots/task02-health.png) |
| 03 | Вход в веб-интерфейс | Экран приветствия и рабочий раздел репозиториев после входа | [Приветствие](screenshots/task03-login.png) · [Рабочий интерфейс](screenshots/task04-repo-ui.png) |
| 04 | Создание репозитория | Подтверждение создания `myapp-local` в интерфейсе | [Открыть](screenshots/task04-repo-ui.png) |
| 05 | Список репозиториев через API | В ответе есть `myapp-local` с типами `LOCAL` и `Generic` | [Открыть](screenshots/task05-repo-api.png) |

## Публикация и скачивание

| № | Задание | Что смотреть | Скриншот |
| --- | --- | --- | --- |
| 06 | Сборка архива | Архив `myapp-1.0.0.tar.gz` содержит `VERSION` и `main.py` | [Открыть](screenshots/task06-build-app.png) |
| 07 | Загрузка артефакта | Ответ Artifactory с путём и контрольными суммами архива | [Открыть](screenshots/task07-upload.png) |
| 08 | Просмотр артефакта | Карточка `myapp-1.0.0.tar.gz` в дереве артефактов | [Открыть](screenshots/task08-ui-artifact.png) |
| 09 | Скачивание артефакта | Скачанный архив весит 209 байт и содержит оба файла | [Открыть](screenshots/task09-download.png) |
| 10 | Сверка SHA-256 | Локальная сумма архива совпадает со значением из API | [Локально](screenshots/task10-verify-local.png) · [Ответ API](screenshots/task10-verify-api.png) |
| 11 | Публикация новой версии | В дереве репозитория видны папки версий `1.0.0` и `1.0.1` | [Открыть](screenshots/task11-new-version.png) |

## Метаданные, целостность и поиск

| № | Задание | Что смотреть | Скриншот |
| --- | --- | --- | --- |
| 12 | Метаданные файла | Размер, путь, даты и контрольные суммы в ответе Storage API | [Открыть](screenshots/task12-file-info.png) |
| 13 | Извлечение SHA-256 | Вывод `info.sh` со значениями SHA-256 из ответа API | [Открыть](screenshots/task13-pipe.png) |
| 14 | Загрузка с проверкой SHA-256 | Верная сумма — HTTP `201`. Неверная сумма — HTTP `409`, файл по новому пути не появился. | [Успешная загрузка](screenshots/task14-checksum-201.png) |
| 15 | Поиск через AQL | По фильтру пути `myapp/1.0.0*` найден один архив | [Открыть](screenshots/task15-aql.png) |

### 02. Коды ответа проверки готовности

```text
GET /router/api/v1/system/health  200
GET /ui/                         200
```

### 13. Конвейер из `info.sh`

```bash
curl -s -u "admin:$PASSWORD" \
  'http://localhost:8081/artifactory/api/storage/myapp-local/myapp/1.0.0/myapp-1.0.0.tar.gz' \
  | grep 'sha256' | cut -d'"' -f4
```

Две одинаковые строки в выводе относятся к полям `checksums.sha256` и `originalChecksums.sha256`.

### 14. Попытка загрузки с неверной SHA-256

Для проверки использован новый путь в `myapp-local`, чтобы сохранить ранее опубликованный архив. При загрузке с заголовком `X-Checksum-Sha256: 0000` Artifactory вернул HTTP `409`. Storage API после запроса вернул HTTP `404` для пробного пути.

### 15. Итоговый запрос AQL

```text
items.find({"repo":"myapp-local","path":{"$match":"myapp/1.0.0*"}})
```
