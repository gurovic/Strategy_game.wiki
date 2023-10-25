# Определение
*`InvokerMultiRequest`* - класс, хранящий в себе несколько `InvokerRequest`, которые необходимо запустить одновременно.
Объекты *`InvokerMultiRequest`* хранятся в очереди `InvokerMultiRequestPriorityQueue`.

# Атрибуты `InvokerMultiRequest`
- `invoker_requests`
  Список соответствующих `InvokerRequest`
- `invoker_requests_count`
  Количество `InvokerRequest` в текущем `InvokerMultiRequest`
- `priority`
  Приоритет запуска `InvokerMultiRequest`
  Все `InvokerRequest` в одном `InvokerMultiRequest`имеют одинаковый приоритет
- `creator`
  Пользователь или класс, создавший соответствующий `InvokerMultiRequest`, то есть класс создавший `InvokerMultiRequest` должен будет передать `creator=self`
- `time_created`
  Время создания `InvokerMultiRequest`
- `id`
  `id` конкретного `InvokerMultiRequest`
- `InvokerMultiRequestPriorityQueue`
  ссылка на `InvokerMultiRequestPriorityQueue`
- `invoker_reports`
  Список `InvokerReport`, которые после завершения последнего `InvokerRequest`, это  `InvokerMultiRequest` будет возвращать своему создателю

# Методы `InvokerMultiRequest`
- `__init__`
  1. Инициализируются все переменные
  2. Добавляет себя в `InvokerMultiRequestPriorityQueue`
  ```python
        def __init__(self, invoker_requests: [InvokerRequest], creator, priority):
          self.invoker_requests = invoker_requests
          self.invoker_priority_queue = InvokerMultiRequestPriorityQueue()
          self.invoker_requests_count = len(invoker_requests)
          self.creator = creator
          self.priority = priority
          self.invoker_reports = []
          self.pub_date = timezone.now()
          self.invoker_priority_queue.add(self, self.priority)
          self.id = random.randint(1, 1000000000000)
  ```
- `run`
  1. Эту функцию использует `InvokerMultiRequestPriorityQueue`, когда хочет запустить отдельный `InvokerMultiRequest`. `InvokerMultiRequestPriorityQueue` передает в эту функцию `id` свободных `Invoker`, готовых для запуска данного `InvokerMultiRequest`.
  2. `run` распределяет свободные `Invoker` по `InvokerRequest`, после этого передает `InvokerRequest` соответствующий `id` свободного `Invoker`. Также `run` дает каждому `InvokerRequest` ссылку на `self`, так что после выполнения своей задачи `InvokerRequest` должен будет вызвать метод `notify` у `InvokerMultiRequest`.
- `notify`
  1. Эту функцию вызывает `InvokerRequest` когда заканчивает свою работы. Он передает туда `InvokerReport`, сформированный после окончания работы некоего `Invoker`. После этот `InvokerReport` добавляется в `self.invoker_reports`
  2. Когда последний `InokerReport` завершил свою работу, метод возвращает своему создателю `self.invoker_reports`

# С какими классами взаимодействует `InvokerMultiRequest`
- Классом которому нужно запустить какой-либо процесс
  1. класс будет сначала создавать несколько `InvokerRequest`, потом создавать `InvokerMultiRequest` и давать ему список этих `InvokerRequest`
  2. `InvokerMultiRequest` будет вызывать метод `notify` у класса-создателя
- `InvokerMultiRequestPriorityQueue`
  1. `InvokerMultiRequest` при создании его будет добавлять себя в `InvokerMultiRequestPriorityQueue`
  2. `InvokerMultiRequestPriorityQueue` будет запускать `InvokerMultiRequest`
- `InvokerRequest`
  1. `InvokerMultiRequest` будет вызывать метод `run` `InvokerRequest`
  2. `InvokerRequest` будет вызывать метод `notify` у `InvokerMultiRequest`
