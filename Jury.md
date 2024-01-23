Jury - класс с помощью которого происходит взаимодействие между `play` и стратегиями во время проведения `battle`.

Атрибуты:
* `strategies_list` - список стратегий (инвокеров)
* `play` - `play` для текущего `battle` (инвокер)
* `strategies_process` - список `InvokerProcess` стратегий
* `game_state` - состояние игры (play, end)

Методы:
* `__init__` - получает список стратегий, которые запускают стратегии
* `get_strategies_processes_stdout` - получает процессы запускаемых стратегий их упорядочивает.
* `get_play_process` - получает процесс запускаемого play
* `read_play` - читает буфер play
* `send_to_strategy(number_of_strategy, data)` - отправляет стратегии информацию

# Связанные классы
## InvokerMultiRequest
атрибуты
* `type` - тип (play, strategy)