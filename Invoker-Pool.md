#### Определение

_`InvokerPool`_ - класс, который хранит в себе все `Invoker` и поддерживает информацию об их статусе.  
`InvokerPool` будет присылать всю информацию о запусках его различных методов в лог через `Logger`

`InvokerPool` является `Singleton` классом

---

#### Переменные которые хранит `InvokerPool`

##### Константы

- `ALL_INVOKERS_COUNT` - количество всех `Invoker`,  берется из `SETTINGS.py`
- `GET_FREE_INVOKERS_COUNT_INVOKERS` - текст для логирования запросов на взятие количества свободных `Invoker`
- `FREE_INVOKER` - текст для логирования запросов на освобождение какого-либо `Invoker`
- `GET_INVOKERS` - текст для логирования запросов на занятие некоторых `Invoker`
##### Другие Переменные

- `invoker_multi_request_priority_queue` - ссылка на `InvokerMultiRequestPriorityQueue`
- `free_invokers_count` - количество свободных `Invoker`
- `all_invokers` - список всех `Invoker`

---

#### Глобальные функции `InvokerPool`

- `__init__`
    1. Метод инициализирует все переменные из списка **"Другие переменные"**
- `get_free_invokers_count`
    1. Вызывается `InvokerMultiRequestPriorityQueue` для понимания количества свободных `Invoker`
    2. Метод возвращает количество `Invoker` у которых статус **FREE**
- `free`
    1. Метод вызывается `InvokerRequest` после завершение его работы с данным ему `Invoker`
    2. Метод принимает `id` `Invoker`, затем обновляет количество свободных `Invoker` и меняет статус по `id` с **WORKING** на **FREE**
- `get(need_count)`
    1. Метод вызывается `InvokerMultiRequestPriorityQueue` и принимает количество нужных ему `Invoker` после чего `InvokerPool` меняет статус такого количества `Invoker` с **FREE** на **WORKING** и возвращает список `id` `Invoker`, статус которых он поменял.
- `create_invokers`
    1. Метод вызывается 1 раз: в начале работы сервера. Создаётся заданное в настройках количество инвокеров (берется из `SETTINGS.py`). Прописано в стартовом файле сервера.

---
#### С какими классами взаимодействует `InvokerPool`

- `InvokerMultiRequestPriorityQueue` - вызывает метод `get` у `InvokerPool`, когда нужно будет забронировать какое-то кол-во инвокеров
- `InvokerRequest` - вызывает метод `free`, когда он получил `InvokerReport`, в метод передает `id` Инвокера
- `Logger`