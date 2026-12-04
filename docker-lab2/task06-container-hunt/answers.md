# 06. Охота за контейнерами

1. Из пяти учебных контейнеров работают четыре. `ghost-01` виден только в полном списке со статусом `Exited (1)`. Команды: `docker ps` и `docker ps -a`.
2. Последняя строка `ghost-01`: «я был здесь, но мне пора». Команда: `docker logs ghost-01`.
3. Внешний порт `web-01` — `18080`, он направлен на порт `80` контейнера. Команда: `docker port web-01 80/tcp`. Вывод: `0.0.0.0:18080` и `[::]:18080`. В браузере на `localhost:18080` открылась стандартная страница «Welcome to nginx!».
4. IP-адрес `cache-01` внутри сети Docker — `192.168.215.5`. Команда: `docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' cache-01`.
5. Учебный пароль `db-01` — `hunter2`. Он задан в `prepare.sh` и виден в поле `Config.Env` как переменная `POSTGRES_PASSWORD`. Команда: `docker inspect -f '{{range .Config.Env}}{{println .}}{{end}}' db-01`.
6. Самый большой образ из учебного набора — `postgres:16-alpine`, 411 541 497 байт (около 411,5 МБ). Команда: `docker image inspect --format '{{index .RepoTags 0}} {{.Size}}' nginx:alpine redis:7-alpine postgres:16-alpine alpine:latest`.
7. `sleeper-01` выполняет `sleep 3600`. Команда: `docker inspect -f '{{json .Config.Cmd}}' sleeper-01`. Вывод: `["sleep","3600"]`.

**Кто может прочитать пароль из переменной окружения?** Значение видно в `Config.Env` любому пользователю с правом просматривать конфигурацию контейнера через Docker API. Например, его может прочитать администратор Docker или Portainer с доступом к этому окружению. Поэтому переменная окружения сама по себе не скрывает пароль от людей с таким доступом.
