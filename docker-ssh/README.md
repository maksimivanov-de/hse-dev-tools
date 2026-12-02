# Лабораторная работа по Docker — SSH, SCP и Compose

[К списку работ](../README.md)

В лабораторной работе проверены подключение к SSH-серверу в контейнере Ubuntu, вход по ключу и передача файлов между хостом и контейнером. Для Flask и PostgreSQL подготовлена конфигурация Docker Compose.

## SSH и передача файлов

| № | Задание | Результат | Подтверждение |
| --- | --- | --- | --- |
| 01 | SSH-сервер в контейнере | Соединение с `localhost:2222` установлено. Сервер ответил `OpenSSH_10.2p1 Ubuntu-2ubuntu3.8`. | [Подключение к SSH](screenshots/task01-ssh-server.png) |
| 02 | Вход по ключу | Команда `hostname` через SSH вернула `c770362f8b17` без запроса пароля. | [Вход по ключу](screenshots/task02-03-ssh-keys-and-scp.png) |
| 03 | Копирование файлов через SCP | После копирования на хосте прочитан `testfile.txt` с текстом `Hello from container`, а в контейнере — `hostfile.txt` с текстом `Hello from host`. | [Передача файлов](screenshots/task02-03-ssh-keys-and-scp.png) |

## Docker Compose

### 04. Конфигурация Flask и PostgreSQL

В [docker-compose.yml](docker-compose.yml) описаны два сервиса. `web` собирается из Dockerfile задания 04 и публикует порт Flask `5001`. `db` запускается из образа `postgres:13`, доступен приложению внутри сети Compose по имени `db` и хранит данные в томе `pgdata`.

При первой инициализации базы на пустом томе PostgreSQL выполнит `init.sql`, создаст таблицу `users` и добавит записи `Alice`, `Bob` и `Charlie`.

### 05. Запуск стека через Compose

`docker compose ps` показал оба сервиса (`web` и `db`) в состоянии `Up`. Запрос `curl http://localhost:5001` вернул HTML со списком пользователей `Alice`, `Bob` и `Charlie`. После проверки стек остановлен командой `docker compose down`. [Скриншот терминала](screenshots/task05-compose-up.png)

**Что произойдёт при `docker compose down -v`?** В этом проекте команда удалит том `pgdata` вместе с таблицей `users` и её данными. При следующем запуске PostgreSQL инициализирует новый том, а `init.sql` заново создаст таблицу с тремя исходными записями. Обычный `docker compose down` сохраняет том и данные.

### 06. Публикация образа в Docker Hub

Команда `docker push maksimivanovde/myapp-web:latest` завершилась успешно. Публикацию тега `latest` подтверждает строка с digest образа. [Скриншот `docker push`](screenshots/task06-dockerhub.png)

**Чем `build: .` отличается от `image:`?** `build: .` собирает образ из Dockerfile, используя текущую папку как контекст сборки. `image: maksimivanovde/myapp-web:latest` указывает готовый образ. Если его нет локально, Compose скачает его из Docker Hub.

После скачивания образа из Docker Hub сервис `web` запущен из `maksimivanovde/myapp-web:latest`, а `db` — из `postgres:13`. Команда `curl -i http://localhost:5001` вернула `HTTP/1.1 200 OK` и список пользователей `Alice`, `Bob` и `Charlie`. [Скриншот проверки запуска](screenshots/task06-compose-published-image.png)
