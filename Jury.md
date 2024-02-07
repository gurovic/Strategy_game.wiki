Jury - класс с помощью которого происходит взаимодействие между `play` и стратегиями во время проведения `battle`.

Атрибуты:
* `invoker_multi_request` - `invoker_multi_request` для данного `battle`
* `play_invoker_request` - `invoker_request` для текущего `battle`
* `strategies_invoker_requests` - `invoker_request` для стратегий `battle`
* `play_process` - `invoker_process` `play`- a
* `strategies_process` - `invoker_process` стратегий.
* `game_state` - состояние игры
* `jury_report` - жюри репорт в котором хранится весь текст выведенный плеем и стратегиями, и все состояния доски на каждом ходу. Также хранит табличку баллов для каждой стратегии(подробнее в вики)

Методы:
* `__init__` - получает список стратегий и `play` для `battle`(`invoker_request` и `invoker_multi_request`)
* `perform_play_command` - проделывает одну итерацию `battle`: собирает `output` по стратегиям и передаёт его `play`, после чего `play` возвращает  информацию по передачи `input` стратегиям. 

# Связанные классы
## InvokerMultiRequest
атрибуты
* `type` - тип (play, strategy)