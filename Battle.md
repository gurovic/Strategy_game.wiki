#### Определение
`Battle` - класс, который хранит всю информацию о батлах.

#### Поля
* `game` - игра
* `players` (через вспомогательный класс `PlayersInBattles`)
* `status` - проведен / не проведен
* `total_time` - суммарное время проведения батла
* `moves` - файл ходов
* `play_status` - статус выполнения play

#### Вспомогательный класс `PlayersInBattles`
Поля
* `player`
* `battle`
* `number`
* `strategy`
* `strategy_end`
* `is_win`
* `points`