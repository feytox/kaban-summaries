---
date: 2026-12-02
ingest: full
links:
  - https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8
---
# L08. Продвинутая асинхронность

Код лектора сокращён. Пример с `ForEachAsync` восстановлен по объяснению, обработчик с `await` адаптирован из документации.

## Кооперативная отмена

**CancellationToken** - сигнал операции, что её результат больше не нужен. Вызывающий запрашивает отмену через `CancellationTokenSource.Cancel()`, а операция сама выбирает, где отреагировать. ([13:44](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=824))

```csharp
using var source = new CancellationTokenSource();
var token = source.Token;
var task = new Task(() =>
{
    while (true)
    {
        token.ThrowIfCancellationRequested();
        Thread.Sleep(100);
    }
}, token);
task.Start();
source.Cancel();
try
{
    await task;
}
catch (OperationCanceledException)
{
    Console.WriteLine(task.Status);
}
```

### Отмена задачи и отмена ожидания

В примере выше один токен передан конструктору `Task` и проверяется внутри делегата. Если делегат успел запуститься, `ThrowIfCancellationRequested()` бросит исключение с токеном, который задача узнает как свой. ([17:34](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=1054))

| Куда передан отменённый токен | Что прерывается                                    | Статус задачи                  | Что увидит вызывающий                                                                            |
| ----------------------------- | -------------------------------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------ |
| В конструктор и в тело задачи | Тело бросило исключение со своим токеном           | `Canceled`                     | `await` сообщает об отмене. У `Wait()` внутри `AggregateException` будет `TaskCanceledException` |
| Только в тело задачи          | Тело бросило исключение с чужим для задачи токеном | `Faulted`                      | У `Wait()` внутри `AggregateException` будет исходное `OperationCanceledException`               |
| Только в `Wait(token)`        | Прервано ожидание ещё работающей задачи            | Задача может продолжать работу | Сам вызов `Wait(token)` бросает `OperationCanceledException`                                     |

По лектору, в демонстрации `Wait(token)` вернул исходное исключение задачи благодаря совпадению токенов. ([19:52](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=1192))

По документации у ожидания собственный сигнал отмены. Если он прервал ожидание, по одному исключению из `Wait(token)` нельзя определить, завершилась ли сама задача (вне конспекта). [Task.Wait](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task.wait?view=net-8.0), [отмена задач](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-cancellation)

### Где проверять токен

Проверять токен стоит в долгих операциях: через несколько итераций вычисления или внутри библиотечного вызова, которому передали токен. После частичной записи реши, можно ли оставить данные в таком виде, нужно ли откатить изменения или закончить запись. ([22:30](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=1350), [24:26](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=1466), [27:46](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=1666))

По лектору, клиентский токен передаётся по сети, и сервер берёт его из запроса. ([29:04](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=1744))

В ASP.NET Core свойство `HttpContext.RequestAborted` даёт серверный токен, который сигнализирует о прерывании запроса клиентом или сервером. (вне конспекта, [HttpContext](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/use-http-context#requestaborted))

### Таймаут и несколько источников отмены

Таймаут сам подаёт сигнал отмены. Связанный токен срабатывает при отмене любого исходного. ([34:05](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=2045), [35:32](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=2132))

```csharp
using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(5));
using var linked = CancellationTokenSource.CreateLinkedTokenSource(timeout.Token, requestToken);
using var registration = linked.Token.Register(() => Console.WriteLine("Canceled!"));
await Task.Delay(Timeout.InfiniteTimeSpan, linked.Token);
```

`IsCancellationRequested` позволяет выйти обычным путём. `Register` добавляет обработчик отмены, который `Cancel()` выполняет синхронно. ([33:24](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=2004), [37:33](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=2253))

## Вложенные исключения задач

При ошибках [[mtap-L06-plinq-и-tpl#Дочерние задачи|присоединённых дочерних задач]] внутри `AggregateException` могут быть другие `AggregateException`. `Flatten()` убирает вложенные обёртки, затем `Handle` принимает обработанные исключения по `true` и выбрасывает оставшиеся в новой обёртке. ([10:22](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=622), [13:01](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=781))

```csharp
try
{
    task.Wait();
}
catch (AggregateException error)
{
    error.Flatten().Handle(CanHandle);
}
```

## Число потоков в ThreadPool

Пул меняет число потоков по нагрузке: лишние воркеры удорожают линейный поиск работы по [[mtap-L05-пул-потоков-и-data-parallelism#Локальные очереди и work stealing|чужим очередям]]. `SetMaxThreads` задаёт предел активной работы, сверх которого задания ждут в очереди. ([42:16](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=2536), [45:38](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=2738))

По лектору, при появлении работы пул сразу создаёт потоки до значения `SetMinThreads`. ([44:30](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=2670))

Пул создаёт потоки по мере поступления работы, а минимум задаёт порог, после которого включается алгоритм регулирования их числа. (вне конспекта, [SetMinThreads](https://learn.microsoft.com/en-us/dotnet/api/system.threading.threadpool.setminthreads?view=net-8.0))

Первый аргумент методов настройки относится к воркерам, второй - к потокам обработки завершений ввода-вывода. ([46:32](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=2792))

```csharp
ThreadPool.GetMinThreads(out _, out var minIo);
ThreadPool.GetMaxThreads(out _, out var maxIo);
ThreadPool.SetMinThreads(42, minIo);
ThreadPool.SetMaxThreads(64, maxIo);
```

## Асинхронная блокировка

`SemaphoreSlim(1, 1)` пропускает в [[mtap-L02-блокирующая-синхронизация#Гонка и критическая секция|критическую секцию]] по одной операции. Разрешение можно вернуть из другого потока, поэтому внутри секции можно делать `await`. ([53:57](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=3237), [59:09](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=3549))

```csharp
using var semaphore = new SemaphoreSlim(1, 1);
var lockTaken = false;
try
{
    await semaphore.WaitAsync(token);
    lockTaken = true;
    await Task.Delay(100, token);
}
finally
{
    if (lockTaken)
        semaphore.Release();
}
```

`finally` возвращает разрешение и при исключении в секции. Флаг нужен, когда захват внутри `try`: отменённый `WaitAsync` мог выйти до захвата. ([56:45](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=3405), [01:02:31](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=3751))

По лектору, повторный вход через `WaitAsync` из того же потока допустим, а `Wait` в такой ситуации даёт дедлок. ([58:01](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=3481))

Оба метода расходуют разрешения независимо от потока и при нулевом счётчике ждут освобождения места: `Wait` блокирует поток, `WaitAsync` возвращает задачу ожидания. (вне конспекта, [SemaphoreSlim](https://learn.microsoft.com/en-us/dotnet/api/system.threading.semaphoreslim?view=net-8.0))

## Асинхронный перебор

**IAsyncEnumerable<>** - последовательность, у которой следующий элемент можно ждать асинхронно через `await foreach`. Так клиент базы может выдавать результаты по мере получения страниц по сети. ([01:08:40](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=4120), [01:10:03](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=4203))

```csharp
await foreach (var item in ReadAsync())
    Console.WriteLine(item);

static async IAsyncEnumerable<int> ReadAsync()
{
    for (var i = 0; i < 100; i++)
    {
        await Task.Delay(i % 10 * 100);
        yield return i;
    }
}
```

`Parallel.ForEachAsync` ждёт асинхронное тело каждой итерации и ограничивает число одновременных итераций через `MaxDegreeOfParallelism`. В лекции им заменяют [[mtap-L07-асинхронность-и-async-await#Много асинхронных задач|ручной семафор на 10 сетевых запросов]]. ([09:05](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=545))

```csharp
await Parallel.ForEachAsync(items, new ParallelOptions { MaxDegreeOfParallelism = 10 },
    async (item, token) => await ProcessAsync(item, token));
```

По лектору, `WhenAll` сам запускает все переданные ему задачи. ([07:00](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=420))

`WhenAll` перебирает вход и ждёт задачи: в ленивом `Select` операции запускаются при вызове асинхронной лямбды, а задаче в статусе `Created` по-прежнему нужен `Start()`. (вне конспекта, [модель TAP](https://learn.microsoft.com/en-us/dotnet/standard/asynchronous-programming-patterns/task-based-asynchronous-pattern-tap#task-status))

## Контекст продолжения и дедлок в WinForms

В WinForms **контекст синхронизации** направляет продолжение после `await` обратно в UI-поток. Если обработчик кнопки вызвал `Wait()`, поток ждёт задачу, а задача ждёт этот же поток для продолжения. ([01:13:11](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=4391), [01:16:16](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=4576))

По лектору, `ConfigureAwait(false)` даёт другой поток для продолжения, и он может обновить окно. ([01:19:43](https://kontur.ktalk.ru/recordings/olHcHzOH54VWA4REAQM8?t=4783))

`ConfigureAwait(false)` убирает требование вернуться в исходный контекст, поэтому продолжение может пойти на другом потоке или остаться на текущем, если задача уже завершилась. (вне конспекта, [ConfigureAwait FAQ](https://devblogs.microsoft.com/dotnet/configureawait-faq/))

Обновляй элементы WinForms из UI-потока: асинхронный обработчик отдаёт управление на время `await` и возвращается в UI-контекст для обновления. (вне конспекта, [события WinForms](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/forms/events#async-event-handlers), [доступ к элементам](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/how-to-make-thread-safe-calls))

```csharp
button.Click += async (_, __) =>
{
    await Task.Delay(100);
    Text = "Clicked!";
};
```

> [!note]- Пропущено
> Повтор L07, история про репликацию, метрики и приоритеты пула, чтение реализации `SemaphoreSlim`, переподключения, темы для дальнейшего чтения: `volatile`, `AsyncLocal`, `ValueTask`.
