# Лабораторная работа №8 — Docker Compose

## Тема работы

Развёртывание многоконтейнерного приложения и настройка системы мониторинга с использованием Docker Compose.

## Цель работы

Изучить принципы работы Docker Compose, развернуть веб-приложение Flask + Redis со счётчиком посещений и настроить мониторинг доступности сервисов с использованием Prometheus, Grafana и Blackbox Exporter.


## 1. Архитектура проекта

В рамках лабораторной работы развёртываются два многоконтейнерных стека:

1. Flask + Redis — веб-приложение со счётчиком посещений.
2. Prometheus + Grafana + Blackbox Exporter — система мониторинга.

Для взаимодействия контейнеров используется общая Docker-сеть `lab08_network`.

## 2. Подготовка окружения

Установка Docker Compose:

```bash
sudo apt update
sudo apt install -y docker-compose-v2
```

Проверка установленных компонентов:

```bash
docker --version
docker compose version
```

Создание общей сети для контейнеров:

```bash
docker network create lab08_network
```

## 3. Развёртывание Flask + Redis

Приложение Flask реализует счётчик посещений веб-страницы. Значение счётчика хранится в базе данных Redis и увеличивается при каждом обращении к главной странице приложения.

Для сборки и запуска используются следующие файлы:

- `flask_app/app.py` — исходный код приложения.
- `flask_app/Dockerfile` — инструкция сборки Docker-образа.
- `flask_app/requirements.txt` — зависимости Python.
- `flask_app/compose.yaml` — конфигурация сервисов Flask и Redis.

Запуск приложения из корневого каталога проекта:

```bash
cd flask_app
docker compose up -d --build
```

Проверка состояния контейнеров:

```bash
docker compose ps
```

Проверка работы веб-приложения:

```bash
curl http://localhost:8000/
```

При повторном обращении к приложению значение счётчика увеличивается.

Адрес веб-приложения: http://localhost:8000
<img width="1308" height="425" alt="Снимок экрана 2026-12-09 012519" src="https://github.com/user-attachments/assets/c4042392-6564-45d6-abd8-94d1e48a7056" />


## 4. Развёртывание системы мониторинга

Для мониторинга используются три сервиса:

- Prometheus — сбор и хранение метрик.
- Grafana — визуализация метрик.
- Blackbox Exporter — проверка доступности HTTP-сервисов.

Конфигурационные файлы:

- `monitoring/compose.yaml` — описание контейнеров мониторинга.
- `monitoring/prometheus.yml` — конфигурация сбора метрик.
- `monitoring/blackbox.yml` — конфигурация HTTP-проверок.
- `monitoring/grafana/datasource.yml` — настройка источника данных Grafana.

Запуск системы мониторинга:

```bash
cd ~/devops_labs/docker_lab_L08/monitoring
docker compose up -d
```

Проверка запущенных контейнеров:

```bash
docker ps
```

### Результат запуска контейнеров

<img width="1248" height="334" alt="Снимок экрана 2026-12-09 022211" src="https://github.com/user-attachments/assets/30fbaf40-e165-4390-855b-aa597bb0b732" />


## 5. Настройка Prometheus

Prometheus выполняет сбор метрик с настроенных источников данных, включая Blackbox Exporter.

Веб-интерфейс Prometheus доступен по адресу:

http://localhost:9090

### Веб-интерфейс Prometheus

Для проверки состояния источников метрик используется раздел Status → Targets.

Адрес страницы: http://localhost:9090/targets

### Проверка источников метрик

<img width="1255" height="897" alt="Снимок экрана 2026-12-09 022454" src="https://github.com/user-attachments/assets/40ebee20-da32-4a90-ae59-ad46378722fb" />
<img width="1237" height="497" alt="Снимок экрана 2026-12-09 022510" src="https://github.com/user-attachments/assets/c28ecf01-52d1-4b6c-ba40-a8895f3963c4" />


## 6. Настройка Blackbox Exporter

Blackbox Exporter используется для проверки доступности веб-приложения и HTTP-сервисов.

В конфигурации применяется модуль `http_2xx`, который выполняет HTTP-запросы к указанным целям.

Основные метрики мониторинга:

| Метрика | Назначение |
|---|---|
| `probe_success` | Результат проверки доступности |
| `probe_http_status_code` | HTTP-код ответа сервера |
| `probe_duration_seconds` | Продолжительность проверки |
| `up` | Состояние сбора метрик Prometheus |

Проверка доступности Flask:

```bash
curl -s "http://localhost:9115/probe?target=http://web:5000/&module=http_2xx" | grep -E '^probe_success|^probe_http_status_code|^probe_duration_seconds'
```

Значение `probe_success = 1`
соответствует успешной проверке доступности сервиса.

### Результаты проверки Blackbox Exporter

<img width="1253" height="932" alt="Снимок экрана 2026-12-09 030959" src="https://github.com/user-attachments/assets/8a0be2bd-7a6f-4fb0-a511-c893e3d79261" />


## 7. Настройка Grafana

Grafana используется для визуализации метрик, полученных из Prometheus.

Веб-интерфейс Grafana доступен по адресу:

http://localhost:3000

В качестве источника данных используется Prometheus:

```text
http://prometheus:9090
```

### Подключение источника данных

<img width="1261" height="141" alt="Снимок экрана 2026-12-09 022958" src="https://github.com/user-attachments/assets/c9c5e605-24ac-4e17-a61f-6f78536377cd" />


Для отображения результатов мониторинга используется дашборд Blackbox Exporter (HTTP prober) с идентификатором 13659.

Дашборд позволяет отслеживать доступность HTTP-сервисов, коды ответа и время выполнения запросов.

### Результаты мониторинга в Grafana

<img width="1271" height="981" alt="Снимок экрана 2026-12-09 025116" src="https://github.com/user-attachments/assets/c0966024-57dd-49ef-87a5-b29cc9ac16e8" />


## 8. Адреса сервисов

| Сервис | Адрес |
|---|---|
| Flask | http://localhost:8000 |
| Redis | redis:6379 (внутренняя сеть Docker) |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |
| Blackbox Exporter | http://localhost:9115 |

## 9. Остановка сервисов

Из корневого каталога проекта:

```bash
docker compose -f monitoring/compose.yaml down
docker compose -f flask_app/compose.yaml down
```

Для повторного запуска:

```bash
docker compose -f flask_app/compose.yaml up -d
docker compose -f monitoring/compose.yaml up -d
```

## Вывод

В ходе лабораторной работы были изучены принципы развёртывания многоконтейнерных приложений с использованием Docker Compose.

Развёрнуто веб-приложение Flask + Redis со счётчиком посещений. Настроена система мониторинга на основе Prometheus, Grafana и Blackbox Exporter.

Получены метрики доступности HTTP-сервисов и выполнена их визуализация в Grafana.
