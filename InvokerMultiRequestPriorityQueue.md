#### Определение

`InvokerMultiRequestPriorityQueue` - класс, являющийся `Singleton`, отвечающий за помещение, хранение и запуск `InvokerMultiRequest`.

#### Атрибуты

- `invoker_multi_request_queue` - Очередь `InvokerMultiRequest`, поддерживающая их в порядке приоритета.
- `invoker_pool` - `InvokerPool`, прикрепленный к текущему `InvokerMultiRequestPriorityQueue`.

#### Публичные методы

- `__init__(self)` - Инициализирует привязанную `PriorityQueue` и `InvokerPool`.
-  `add(self, IMR)` - Добавляет `InvokerMultiRequest` с последующим запуском `self.run()`.
- `run(self)` - При наличии выбирает самый приоритетный `InvokerMultiRequest` в очереди и запускает его если `Invoker` в `InvokerPool` достаточно, после чего опять запускает `self.run()`. В случае невозможности запустить `InvokerMultiRequest` ждёт освобождения `Invoker` или добавления нового `InvokerMultiRequest`.

#### Взаимодействие:
- `InvokerMultiRequestPriorityQueue` может запросить `IP.free_invokers_count` и получить количество свободных `Invoker`. В случае, если `Invoker` достаточно для какой-то задачи, то `IMRPQ` запрашивает `IP.get(need_count)` для получения массива свободных `Invoker`.