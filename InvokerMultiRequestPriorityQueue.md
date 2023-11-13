#### Определение

`InvokerMultiRequestPriorityQueue` - класс, который хранит список `InvokerMultiRequest` и, используя `InvokerPool`, передаёт им свободные инвокеры и запускает их.

---

#### Переменные которые хранит `InvokerMultiRequestPriorityQueue`

##### Константы

`SELECTEDINVOKERS, MULTIREQUESTADDED, MULTIREQUESTSELECTED, MULTIREQUESTLAUNCHED` - Для логирования выданных инвокеров, добавленных реквестов, выбранных реквестов и запущенных реквестов соответственно.

##### Другие Переменные

`invoker_multi_request_priority_queue` - Очередь `InvokerMultiRequest` в формате `{Priority, InvokerMultiRequest}`.

`invoker_pool` - Поддерживание сущности текущего `invokerPool`.

---

#### Глобальные функции

`__init__` - инициализирует себя самостоятельно.

`run` - выбирает самый приоритетный `invokerMultiRequest` из очереди и запускает его.

`add(invokerMultiRequest, priority)` - добавляет `invokerMultiRequest` в очередь с его приоритетом.

---

#### С какими классами взаимодействует

`InvokerPool` для получения списка свободных `Invoker`.

`InvokerMultiRequest` для получения кол-ва необходимых `Invoker`.

---
