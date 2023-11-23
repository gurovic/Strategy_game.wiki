#### Определение

`InvokerRequest` - класс, отвечающий за передачу определенной команды и файлов `Invoker`-у, указанных при его создании. Также обеспечивает передачу `InvokerReport` подписавшимся объектам.

#### Атрибуты

- `command` - Команда, запускающая необходимый файл. Команда содержит информацию об инвокерах, выполняющих другие части команды.
- `files` - Опциональный список мест расположений файлов относительно рабочей директории сайта, которые необходимо скопировать в локальную среду (подразумевается, что все файлы будут приспособлены к хранению в одной директории).
- `preserve_files` - Опциональный список из путей к файлам относительно директории запуска программы (создаётся `InvokerEnvirnoment`), которые будут созданы во время выполнения и сохранены.
- `report_callback` - Опциональная вызываемая функция, получающая аргумент `InvokerReport` (метод `notify` в `InvokerMultiRequest`).
- `process_callback` - Опциональный вызываемый объект, обрабатывающий уведомление с `InvokerProcess` (`notify` класс предка).
- `report` - Возвращается от `Invoker` в метод `notify`.

#### Публичные методы

- `__init__(self, command, files=None, preserve_files=None, report_callback=None, process_callback=None)`
    -  Сохранение параметров команды, файлов, сохранения файлов и callback в себя до момента запуска.

- `run(self, invoker)` `InvokerMultiRequest` использует этот метод при запуске содержащихся объектов `InvokerRequest`.
    
    1. `InvokerRequest` запускает метод `run` предоставленного `Invoker` с сохраненными ранее параметрами и передаёт в него `notify` как `callback`. Запускает `notify_process` с полученным `InvokerProcess`.
- `notify(self, report)` Запускает `report_callback` с аргументом `report`.
- `notify_process(self, process)` Запускает `process_callback` с аргументом `process`.

#### Взаимодействие:
- `InvokerMultiRequest` запускает `InvokerRequest.run(Invoker)` с выданным для его выполнения `Invoker`.
- `InvokerRequest.notify(report)` возвращает своему предку - `InvokerMultiRequest`, `report`, полученный от `Invoker`, использованного для запуска команды.
- `InvokerRequest.notify_process(report)` возвращает своему предку - `InvokerMultiRequest`, `process`, полученный от `Invoker`, использованного для запуска команды.
- `InvokerRequest` запускает `Invoker` со всеми сохранёнными до этого параметрами.