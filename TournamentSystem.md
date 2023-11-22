# Определение
*`TournamentSystem`* - класс который проводит `Battle` турнира в соответствии с заданной турнирной системой, является родительским для дочерних классов конкретных турнирных систем.
<hr>

# Поля `TournamentSystem`
- `tournament` - турниры, которому соответствует турнирная система.
- `battles` - список проведенных `Battle`
<hr>

# Методы `TournamentSystem`
- `__init__(self, tournament)`
- `run_tournament` - запускает турнир. У дочерних классов здесь будет код, отвечающий за проведение турнира по их системе.
- `calculate_places` - расчитывает место каждого участника.
- `finish` - вызывается при завершении турнира. Изменяет `tournament.running_results_status` на `"ended"`, изменяет `tournament.end_time` и.т.д
- `write_battle_result(self, battle)` - вызывается после проведения `Battle`. Изменяет `amount_of_points` участников.
- `notify` - запускается при каждом возвращении подписки. 
<hr>

# С какими классами взаимодействует `TournamentSystem`
- `PlayersInTournament`
- `Game`
- `Battle` - запускается в `start`
<hr>