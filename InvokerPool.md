#### Определение

`InvokerPool` - класс, отвечающий за хранение, поддержание и распределение `Invoker` между другими классами.

#### Атрибуты

- `all_invokers_count` - Количество `Invoker`, содержащееся в текущем `InvokerPool`.
- `all_invokers` - Список самих `Invoker`, в текущем `InvokerPool`.
- `free_invokers_count` - Параметр, возращающий количество свободных `Invoker` в текущем `InvokerPool`.

#### Публичные методы

- `__init__(self, max_invoker_count)` - Инициализирует текущий `InvokerPool` и добавляет в него необходимое количество `Invoker`. Всем инициализированным `Invoker` назначает параметр `callback_free_myself` равным `self.free`.
-  `get(self, need_count)` - Возвращает массив из `Invoker` необходимого размера, в случае недостаточно количества `Invoker` возращает `LowInvokerCap` as `Exceptions`.

#### Взаимодействие:
- `InvokerMultiRequestPriorityQueue` может запросить `IP.free_invokers_count` и получить количество свободных `Invoker`. В случае, если `Invoker` достаточно для какой-то задачи, то запросить `IP.get(need_count)` для получения массива свободных `Invoker`.
- `Invoker` сам освобождает себя при завершении своей работы.