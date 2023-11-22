# Определение
*`TournamentSystem`* - класс который проводит `Battle` турнира в соответствии с заданной турнирной системой, является родительским для дочерних классов конкретных турнирных систем.
<hr>

# Поля `TournamentSystem`
- `tournament` - турниры, которому соответствует турнирная система.
<hr>

# Методы `TournamentSystem`
- `__init__(self)`
- `run_tournament` - запускает турнир. У дочерних классов здесь будет код, отвечающий за проведение турнира по их системе.
- `calculate_places` - расчитывает место каждого участника.
- `finish` - вызывается при завершении турнира. Изменяет `tournament.status` на `ended`, изменяет `tournament.end_time` и.т.д
- `write_battle_result` - вызывается после проведения `Battle`. Изменяет `score` участников.
- `notify` - запускается при каждом возвращении подписки. 
<hr>

# С какими классами взаимодействует `TournamentSystem`
- `PlayersInTournament`
- `Game`
- `Battle` - запускается в `start`
<hr>

# Класс `PlayersInTournament`
- `score` - очки игрока в турнире
- `place` - место игрока в турнире
- `number_of_wins` - количество побед игрока в турнире
- `player_in_battle` - объект типа `PLayersInBattles`. Это поле используется в `Battle`
