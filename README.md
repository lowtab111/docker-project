# Docker Project (JS Fastify Blog)

[![CI/CD](https://github.com/lowtab111/docker-project/actions/workflows/push.yml/badge.svg)](https://github.com/lowtab111/docker-project/actions/workflows/push.yml)

Веб-приложение JS Fastify Blog, упакованное в Docker Compose с Caddy (HTTPS) и PostgreSQL.

## Требования к системе

* **Docker** и **Docker Compose v2** (`docker compose version`)
* **Make**

## Запуск приложения

```bash
git clone https://github.com/lowtab111/docker-project.git
cd docker-project
make setup
make start
```
Приложение будет доступно по адресу **https://localhost** (остановка: `make stop`).

## Запуск тестов

```bash
make ci
```

## Образ на Docker Hub
* **Образ:** `lowtab/docker-project` ([Docker Hub](https://https://docker.com/r/lowtab/docker-project))
* **Образ:** `lowtab/docker-project` ([Docker Hub](https://docker.com))

Узнать, из какого коммита собран образ, можно по тегу с полным SHA коммита или сверив `digest` из сводки **GitHub Actions** командой:
```bash
docker buildx imagetools inspect lowtab/docker-project:<commit-sha>
```
