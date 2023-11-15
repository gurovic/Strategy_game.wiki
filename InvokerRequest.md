### InvokerRequest
#### Определение
*InvokerRequest* - класс, который отвечает за передачу `Invoker`-у определенной команды запуска, указанной при создании, а также за передачу `InvokerReport` подписавшимся объектам.
#### Атрибуты
- `run_command` - Команда, запускающая необходимый файл. Внутри команды содержится информация по инвокерам, которые выполняют другие части команды.
- `time_created` - Время создания `InvokerRequest`.
- `subscribers` - Список подписавшихся классов, который передается в `current_invoker` (описан в функции `run`).
- `report` - Изначально равен `None`. Подробнее описан и используется в функции `run`.
- `preserve_files` - `bool`, говорит о необходимости сохранять файлы, созданные при выполнении программы.
#### Публичные методы
- `__init__(self, run_command, subscribers)`
	- Определяется `time_created`;
	- Передается `current_invoker`;
    - Передается `subscribers`.

- `run(self, current_invoker, preserve_files)`
	`InvokerMultiRequest` использует эту функцию, когда запускает содержащиеся в себе `InvokerRequest`.
	1. `InvokerRequest` запускает переданный `current_invoker` с аргументом `run_command`. После запуска формируется `report`.
	2. После завершения работы, вызывается `InvokerPool.free(current_invoker.id)`, таким образом переданный ранее `Invoker` помечается, как свободный.
	В зависимости от значения `preserve_files`, сохраняет, или не сохраняет файлы, созданные во время запуска.
- `notify(self)`
	Запускает `InvokerMultiRequest.notify(report)`.
#### С какими классами взаимодействует
- `InvokerMultiRequest`
	Отдает команду запуска `InvokerRequest.run(self)`.
- `Invoker`
	Запускается `current_invoker`.
	Также `Invoker` вызывает `InvokerRequest.notify()`.
- `InvokerPool`
	Функция `run` использует `InvokerPool.free()`.
