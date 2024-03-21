# Всё фигня, смотреть в коде

#### Определение

`InvokerMultiRequest` - класс, отвечающий за хранение в себе списка `InvokerRequest`, необходимых для запуска. Обеспечивает сбор `InvokerProcess` и `InvokerReport` с каждого `InvokerRequest`, а затем передачу их всем `subscribers`.

#### Атрибуты

- `subscribers` - Классы, которым, после завершения программы, необходимо вызвать метод `notify` и передать список `InvokerReport`.
- `claimed_reports` - Список уже собранных `InvokerReport` с завершенных `Invoker`.
- `invoker_requests` - Список `InvokerRequest`, которые необходимо запустить.
- `invoker_requests_count` - Количество `InvokerRequest` в `invoker_requests`.
- `invoker_request_ended` - Количество завершенных `InvokerRequest` в определенный момент времени.
- `priority` - Приоритет `InvokerMultiRequest` в очереди. Чем выше приоритет, тем быстрее выполнится `InvokerMultiRequest`.
- `queue_notify_callback` - указатель на функцию, являющуюся методом `notify` у `InvokerMultiRequestPriorityQueue` 

#### Методы

- `__init__(self, invoker_requests, priority)` -
    Список `invoker_requests`, необходимых для запуска, а так же приоритет текущего `InvokerMultiRequest`
- `__lt__(self, other)` -
	Метод(Вернуть True, если должно выполниться быстрее чем `other` и False иначе), позволяющий сравнивать два `InvokerMultiRequest` и выделять более приоритетный.
- `subscribe(self, subscriber)` - добавляет `subcriber` в список `subscribers`.
- `start(self)` -
    Класс, создавший `InvokerMultiRequest` использует этот метод, чтобы добавить `InvokerMultiRequest` в очередь. НЕ ЗАБЫВАЙТЕ ВЫЗЫВАТЬ ЭТОТ МЕТОД ПОСЛЕ СОЗДАНИЯ IMR!!!
- `run(self, invokers)` - 
	`InvokerMultiRequestPriorityQueue` использует этот метод, чтобы запустить текущий `InvokerMultiRequest`, передавая необходимые `Invoker`. `InvokerMultiRequest` запускает метод `run` у каждого своего `InvokerRequest` с выбранным `Invoker`.
- `notify(self, invoker_report)` - 
	Собирает все `InvokerReport` от своих `InvokerRequest`. Когда все `InvokerReport` собраны, запускает метод `notify` у своих `subscribers`, передавая массив собранных `InvokerReport`.
- `send_processes(self)` - собирает все запущенные `InvokerProcess` от своих `InvokerRequest`. Собранные `InvokerProcess` передаются всем `subscribers` через метод `notify_processes`.

#### Взаимодействие:
- `InvokerMultiRequest` добавляет себя в `InvokerMultiRequestPriorityQueue` для последующего запуска.
- `InvokerMultiRequest` запускает имеющиеся `InvokerRequest` и получает от них `InvokerReport`.
- `InvokerMultiRequest` запускает метод `notify` у всех своих `subscribers`.
- `InvokerMultiRequest` запускает метод `notify_processes` у всех своих `subscribers`.