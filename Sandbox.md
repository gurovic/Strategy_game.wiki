# Определение
`Sandbox` - класс, благодаря которому создается и запускается `Battle` между загружаемой `strategy` и `ideal_solution` автора.
# Атрибуты
- `battle` - создается в `__init__`
- `game` - получается в `__init__`
- `strategy` - получается в `__init__`

# Методы
- `__init__(game,strategy)` - создает `Battle`, который получает на вход `game` и `strategy`
- `run_battle()` - метод, запускает созданный в `__init__` `Battle`
- `notify(report)` - метод, который вызывается `Battle` и возвращает `report`