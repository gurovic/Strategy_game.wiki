Jury - класс с помощью которого происходит взаимодействие между `play` и стратегиями во время проведения `battle`.

Атрибуты:
* `invoker_multi_request` - `invoker_multi_request` для данного `battle`
* `play_invoker_request` - `invoker_request` для текущего `battle`
* `strategies_invoker_requests` - `invoker_request` для стратегий `battle`
* `play_process` - `invoker_process` `play`- a

Методы:
* `__init__` - получает список стратегий и `play` для `battle`
* `run` - запускает процесс `battle`
* `get_strategies_processes_stdout` - получает вывод запускаемых стратегий
* `get_play_process` - получает процесс запускаемого play
* `read_play` - читает буфер play
* `send_to_strategy(number_of_strategy, data)` - отправляет стратегии информацию

# Связанные классы
## InvokerMultiRequest
атрибуты
* `type` - тип (play, strategy)