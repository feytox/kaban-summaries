---
date: 2026-12-08
ingest: fast
links:
  - https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0
  - https://lections.maslennikovdm.ru/#/lectures/monitoring
---
# L10. Мониторинг: метрики, логи и трассировка

## Что нужно узнать во время сбоя

Мониторинг помогает заметить сбой, найти его причину и увидеть долгосрочный тренд, например оценить, когда закончится место на диске. [[sre-P07-визуализация-grafana|Дашборд]] для дежурного проектируют заранее: какие графики во время сбоя помогут определить, когда он начался и кого затронул? ([12:21](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=741)) ([13:51](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=831)) ([15:14](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=914)) ([16:02](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=962))

При сбое оплаты метрика покажет, как изменилась доля ошибок. В логах за этот интервал можно найти тайм-аут и ID конкретного запроса. Его трасса покажет, какой сервис кого вызвал и где запрос задержался. Долгий вызов сужает поиск причины. ([18:16](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=1096)) ([19:12](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=1152)) ([01:19:19](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=4759)) ([01:20:07](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=4807))

## Что определяет нагрузку от сбора метрик

**Временной ряд** - последовательность числовых значений во времени. В [[sre-P04-логи-и-метрики#Метрики|системе метрик]] отдельный ряд задают имя показателя и сочетание значений его меток, например сервис, метод и статус ответа. ([20:04](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=1204)) ([20:50](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=1250))

**Кардинальность** - число различных значений метки или сочетаний меток. Даже при небольшом числе значений у каждой метки сочетаний может быть много. ID запроса в метке создаёт новый ряд на каждый запрос. Лимит рядов на приложение защищает мониторинг остальных сервисов. ([21:38](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=1298)) ([22:26](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=1346)) ([24:22](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=1462))

При pull коллектор опрашивает приложение: слишком частый сбор расходует ресурсы приложения на подготовку ответа. При push приложение отправляет измерения само и при ошибке может перегрузить общий коллектор. ([25:26](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=1526)) ([26:54](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=1614))

## Что видно между двумя измерениями

**Gauge** - значение на момент измерения, например число занятых соединений. За минуту между опросами пул может несколько раз исчерпаться и освободиться. По двум снимкам этого не видно. ([34:33](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=2073)) ([35:08](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=2108)) ([36:01](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=2161))

**Counter** - счётчик, который накапливает прирост и может сброситься при перезапуске. Для пула при освобождении каждого соединения к счётчику прибавляют время его занятости. Если за минуту 10 соединений суммарно были заняты 5 минут, средняя загрузка пула составила 50%. ([32:56](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=1976)) ([39:36](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=2376)) ([40:25](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=2425))

В [[sre-P06-алерты#PromQL|PromQL]] функция `rate` оценивает прирост каждого счётчика в секунду за выбранное окно с учётом сбросов. Затем `sum` складывает скорости всех экземпляров. Запрос со слайда делит скорость ответов 5xx на скорость всех ответов сервиса за те же 5 минут. ([54:46](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=3286)) ([55:33](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=3333))

```promql
sum(rate(http_requests_total{service="shop", status=~"5.."}[5m]))
/
sum(rate(http_requests_total{service="shop"}[5m]))
```

По лектору, запрос возвращает процент ошибок. ([56:00](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=3360))
(вне конспекта) Результат деления выражен в долях: 0.02 соответствует 2%. [Единицы измерения в Prometheus](https://prometheus.io/docs/practices/naming/#base-units)

## Как оценить задержку по всем экземплярам

У четырёх запросов длительностью 10, 10, 10 и 970 мс среднее равно 250 мс. По нему нельзя понять, сколько пользователей ждали почти секунду. ([43:09](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=2589)) ([43:59](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=2639))

**Гистограмма** - представление распределения с помощью счётчиков. В примере каждый счётчик показывает, сколько запросов уложилось в заданную границу задержки. Границы выбирают по реальным замерам: если почти все запросы быстрее первой границы, различия между ними теряются. ([43:59](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=2639)) ([45:16](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=2716)) ([45:52](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=2752))

**Перцентиль P95** - порог, в который укладываются примерно 95% наблюдений. Медиана соответствует P50. Чтобы оценить P95 всего сервиса, можно сложить счётчики гистограмм с одинаковыми границами и вычислить перцентиль по общему распределению. Усреднение готовых P95 отдельных серверов такого результата не даёт. ([47:41](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=2861)) ([49:40](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=2980)) ([50:23](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=3023))

## Какие детали сохранить для расследования

**[[sre-P03-логирование#Формат и поля|Лог]]** - запись об отдельном событии с отметкой времени. По структурированным полям записи можно отобрать ошибки сервиса или события одного запроса. Если поля читает поддержка или по ним строится отчёт, их формат становится интерфейсом: переименование поля надо согласовать с потребителями. ([56:30](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=3390)) ([57:06](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=3426)) ([01:08:21](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=4101)) ([01:09:45](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=4185))

Систему сбора логов рассчитывают на нагрузку во время сбоя: повторы увеличивают число записей, а стеки вызовов увеличивают их размер. При большом потоке можно сохранять подробности для выборки операций. Решение о записи передают по всей цепочке сервисов, чтобы у выбранной операции сохранилась история. Редкая ошибка может в выборку не попасть. ([01:03:24](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=3804)) ([01:04:09](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=3849)) ([01:04:46](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=3886)) ([01:05:30](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=3930))

**Спан** - участок обработки запроса со временем начала и длительностью. [[devops-L10-трассировки-алерты-grafana#Трассировка показывает, где сломался запрос|Трасса]] объединяет спаны одной операции. Общий ID связывает записи, а ID родительского спана показывает, кто породил каждый вызов, даже если несколько сервисов работали параллельно. Для этого вместе с вызовом передают контекст трассировки. ([01:14:33](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=4473)) ([01:16:13](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=4573)) ([01:16:47](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=4607))

По свежим трассам обращений к базе можно восстановить, какие методы внешнего API от неё зависят. Хранение всех спанов обходится дорого, поэтому часто сохраняют трассы части запросов и ограничивают срок хранения. ([01:26:05](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=5165)) ([01:26:46](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=5206)) ([01:16:47](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=4607)) ([01:17:33](https://tbank.ktalk.ru/recordings/iqco4YQgp47af5dm2DG0?t=4653))

> [!note]- Пропущено
> Повтор шардирования, опрос аудитории, режимы top, пример с рекламным пикселем, обсуждение дашбордов с ИИ.
