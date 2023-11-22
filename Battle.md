# Определение
<code style="font-size:18px;font-weight:900;">Battle</code> - класс, который хранит всю информацию об одном столкновении нескольких стратегий.

Наследуется от <code>model (<b style="color:#d5b778;">django</b>)</code>.

# Атрибуты
* `game` - игра, по которой происходят  
* `players` - ссылка на объекты класса `Player` (через класс `PlayerInBattle`)
* `status` - переменная типа <b style="color: #cf8e6d;">boolean</b>, показывающая был ли проведен этот `Battle`
* `time_start` - время начала `Battle`
* `time_finish` - время конца `Battle`
* `moves` - список ходов, которые были сделаны во время проведения игры

# Методы
* `__init__` получает на вход `game`, `players` в соответствующем порядке
* `run` - запускает проведение `Battle`
* `notify` - метод который вызывается `InvokermultiRequest`, когда завершается выполнение всех процессов нужными `Invoker`

# Класс <code style="font-weight:900;">PlayersInBattles</code>


## Поля
* `player` - ссылка на класс `Player`
* `battle` - ссылка на класс `Battle`, в котором участвует игрок
* `path` - путь к скомпилированному файлу со стратегией
* `id` - id стратегии внутри одного `Battle`
* `is_winner` - является ли эта стратегия победителем