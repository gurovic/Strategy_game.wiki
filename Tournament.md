# Определение
`Tournament` - модель который хранит в себе все данные о турнире: результаты `Battle`, `PlayerInTournament`, таблицу лидеров.
<hr>

# Поля `Tournament`
- `name`
- `game` - `Game`, по которой проводится `Tournament`
- `players` - `Players`, через вспомогательный класс `PlayerInTournament`
- `system` - `TournamentSystem`, класс - система по которой проводится турнир
- `start_time` - время начала турнира
- `end_time` - время окончания турнира
- `running_results_status` - состояние запуска батлов турнира
<hr>

# Методы `Tournament`
- `start`
  Запускает турнир:
Обращается к классу `TournamentSystem`, которая вызывает нужные `Battle`
и считает по сгенерированным `Battle` очки участников.
- `notify` - завершает турнир
<hr>

# Класс `PlayerInTournament`
- `player`  - ссылка на участника турнира
- `tournament` - ссылка на объект класса `Tournament`
- `score` - очки игрока в турнире
- `place` - место игрока в турнире
- `number_of_wins` - количество побед игрока в турнире
- `player_in_battle` - объект типа `PLayersInBattles`. Это поле используется в `Battle`
<hr>

# С какими классами взаимодействует `Tournament`
- `TournamentSystemXXX` - дочерний класс от `TournamentSystem`, где вместо ХХХ будет название типа 
- `PlayersInTournament` - взаимодействует через `TournamentSystem`
- `Game` - взаимодействует через `TournamentSystem`
- `Battle` - взаимодействует через `TournamentSystem`