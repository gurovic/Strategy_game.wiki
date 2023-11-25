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
- `finish` - вызывается при завершении турнира. Вызывает метод `notify` у tournament.
- `write_battle_result(self, battle)` - вызывается после проведения `Battle`. Изменяет `number_of_points` участников.
- `notify` - запускается при каждом возвращении подписки. 
<hr>

# С какими классами взаимодействует `TournamentSystem`
- `PlayersInTournament`
- `Tournament`
- `Battle` - запускается в `run_tournament`
<hr>