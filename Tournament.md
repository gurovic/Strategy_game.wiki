# Определение
*`Tournament`* - модель который хранит в себе все данные о турнире: результаты `Battle`, `PlayersInTournament`, таблицу лидеров.
<hr>

# Поля `Tournament`
- `name`
- `battles` - список проведенным `Battles`
- `game` - `Game`, по которой проводится `Tournament`
- `players` - `Players`, через вспомогательный класс `PlayersInTournament`
- `system` - `TournamentSystem`, класс - система по которой проводится турнир
- `start_time` - время начала турнира
- `end_time` - время окончания турнира
- `answers_sending_status` - состояние принятия/непринятия решений участников турниром
- `counting_results` - состояние подсчёта результатов турнира
- `status` - статус турнира (завершённый/незавершённый).
<hr>

# Методы `Tournament`
- `start`
  Запускает турнир:
Обращается к классу `TournamentSystem`, которая вызывает нужные `Battle`
Потом считает по сгенерированным `Battle` очки участников.
<hr>

# С какими классами взаимодействует `Tournament`
- `PlayersInTournament`
- `Game`
- `Battle`