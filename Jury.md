Jury - класс с помощью которого происходит взаимодействие между `play` и стратегиями во время проведения `battle`.

Атрибуты:
* `play_invoker_request` - `InvokerProcess` play
* `strategy_invoker_requests` - список `InvokerProcess` стратегий
* `game_state` - состояние игры (play, end)

Методы:
* `get_strategies_processes` - получает процессы запускаемых стратегий и как-то их упорядочивает.
* `get_play_process` - получает процесс запускаемого play
* `read_play` - читает буфер play
* `send_to_strategy(number_of_strategy, data)` - отправляет стратегии информацию

# Связанные классы
## InvokerMultiRequest
атрибуты
* `type` - тип (play, strategy)