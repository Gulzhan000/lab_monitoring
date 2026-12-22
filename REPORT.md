# Мониторинг TaskBoard с Prometheus и Grafana

**Выполнила:** Ашуубаева Гулжан

## Как был собран стенд

За основу взяла [проект TaskBoard](https://github.com/sharton/taskboard/tree/15feeb9e89b49eb232bf53ae55b25a11eca4a157). В отдельном файле compose.monitoring.yml добавила Prometheus, Blackbox Exporter и Grafana. Все три сервиса подключила к сети TaskBoard. Приложение проверила по адресу http://127.0.0.1:8888/api/health. Оно вернуло HTTP 200.

Grafana получила источник данных Prometheus по внутреннему адресу http://prometheus:9090. Обе панели Grafana подгружаются из файлов в monitoring/grafana. Стенд запустился в Docker Compose на исполнителе GitHub Actions. Скриншоты сняты в Chromium с работающих страниц Grafana во время проверок.

## Часть 1. Проверка доступности

В monitoring/blackbox.yml настроила HTTP-проверку с ожидаемым кодом 200. В monitoring/prometheus.yml добавила задачу taskboard-health. Prometheus раз в пять секунд запрашивал результат проверки внутреннего адреса http://app:8000/api/health.

Сначала приложение работало и панель показала 1. Затем остановила контейнер app и дождалась значения 0. После повторного запуска app панель снова показала 1.

![Работающее приложение, значение 1](screenshots/01-taskboard-up.png)

![Приложение остановлено, значение 0](screenshots/02-taskboard-down.png)

![Приложение восстановлено, значение 1](screenshots/03-taskboard-restored.png)

## Часть 2. Метрики FastAPI

В requirements.txt добавила prometheus-fastapi-instrumentator. В app/main.py подключила сбор HTTP-метрик и endpoint /metrics. Адреса /metrics и /api/health исключила из этой статистики. В Prometheus добавила задачу taskboard, которая опрашивает app:8000/metrics.

Для проверки повторила 25 раз серию из двух запросов списка и одного запроса отсутствующей задачи. Список задач отвечал кодом 200, а запрос задачи с номером −1 возвращал 404. В Prometheus обе цели были в состоянии UP. На панели Grafana появились доступность 1, интенсивность запросов, линии для групп 2xx и 4xx и график p95.

![Панель Grafana с метриками FastAPI](screenshots/04-taskboard-http-metrics.png)

## Контрольные вопросы

1. **Для чего нужен Prometheus?** Он регулярно собирает и хранит метрики. По ним можно делать запросы за выбранное время.
2. **Для чего нужна Grafana?** Она выводит данные из Prometheus в виде чисел и графиков на панели.
3. **Что показывают значения probe_success?** 1 означает, что HTTP-проверка успешна. 0 означает, что она завершилась ошибкой.
4. **Чем отличаются две проверки?** Blackbox Exporter проверяет, отвечает ли заданный URL. Метрики FastAPI показывают число запросов, коды ответов и задержку по фактическим обращениям к приложению.
5. **Почему при HTTP 404 приложение может быть доступно?** Приложение приняло запрос и ответило, что запрошенный ресурс отсутствует.
6. **Что показывает p95?** Примерно 95% измеренных запросов завершились за это время или быстрее.

## Повторный запуск

Скопируйте .env.example в .env. Для Docker задайте DATABASE_URL со значением postgresql+psycopg://taskboard:taskboard@db:5432/taskboard и POSTGRES_DB, POSTGRES_USER, POSTGRES_PASSWORD со значением taskboard. Остальные параметры можно оставить по образцу.

Запуск требует Docker Compose 2.24.4 или новее.

~~~sh
docker compose -f docker-compose.yml -f compose.monitoring.yml up -d --build
~~~

Grafana открывается на http://127.0.0.1:3000. Обе панели доступны в разделе Dashboards. Prometheus открывается на http://127.0.0.1:9090/targets. Чтобы остановить сервисы и сохранить данные в именованных томах, используйте те же параметры Compose с командой down.
