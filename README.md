# Домашнее задание к занятию «Docker. Часть 2» — Байбаков К. Д.

### Задание 1

Docker Compose установлен: версия 5.7.1. Он позволяет описать контейнеры, их настройки, общие сети и хранилища в одном файле, а затем запускать и останавливать весь стенд одной командой. Для меня это удобный способ повторно разворачивать окружение без ручного ввода отдельных команд для каждого сервиса.

### Задание 2

Начальная конфигурация:

```yaml
version: "3.8"
services: {}
volumes: {}
networks:
  monitoring:
    name: baibakov_kd-my-netology-hw
    ipam:
      config:
        - subnet: 10.5.0.0/16
```

### Задания 3–6

Сервисы Prometheus, Pushgateway и Grafana подключены к общей сети. Для Prometheus и Grafana настроены тома с конфигурацией и данными. Для контейнеров заданы порядок запуска и режим перезапуска `unless-stopped`. Стенд запущен командой `docker compose up -d`.

Итоговый [docker-compose.yml](docker-compose.yml):

```yaml
version: "3.8"

services:
  prometheus:
    image: prom/prometheus:v3.5.0
    container_name: baibakov_kd-netology-prometheus
    restart: unless-stopped
    depends_on:
      - pushgateway
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus
    networks:
      - monitoring

  pushgateway:
    image: prom/pushgateway:v1.11.1
    container_name: baibakov_kd-netology-pushgateway
    restart: unless-stopped
    ports:
      - "9091:9091"
    networks:
      - monitoring

  grafana:
    image: grafana/grafana:12.1.1
    container_name: baibakov_kd-netology-grafana
    restart: unless-stopped
    depends_on:
      - prometheus
    ports:
      - "80:3000"
    environment:
      GF_PATHS_CONFIG: /etc/grafana/custom.ini
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/custom.ini:/etc/grafana/custom.ini:ro
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - ./grafana/dashboards:/var/lib/grafana/dashboards:ro
    networks:
      - monitoring

volumes:
  prometheus-data:
  grafana-data:

networks:
  monitoring:
    name: baibakov_kd-my-netology-hw
    ipam:
      config:
        - subnet: 10.5.0.0/16
```

Конфигурация Prometheus основана на [материалах лекции](https://gitverse.ru/netology/svirt-cicd-homeworks/content/main/lecture_demos/6-04/prometheus/prometheus.yml). Поле `version` добавлено по условию задания; современные версии Compose предупреждают, что оно устарело.

### Задание 7

Метрика отправлена в Pushgateway:

```bash
echo 'baibakov_kd 5' | curl --data-binary @- http://localhost:9091/metrics/job/netology
```

В Grafana выполнен вход с логином `baibakov_kd` и паролем `netology`. Источник данных Prometheus (`http://prometheus:9090`) и дашборд с метрикой `baibakov_kd` настроены через файлы provisioning.

Контейнеры после запуска:

![Вывод docker ps](img/docker-ps.png)

График метрики в Grafana:

![График метрики baibakov_kd](img/grafana.png)

### Задание 8

Контейнеры и сеть остановлены и удалены одной командой `docker compose down`:

![Остановка и удаление контейнеров](img/docker-compose-down.png)
