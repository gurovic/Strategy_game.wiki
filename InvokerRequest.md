#### Определение

`InvokerRequest` - класс, отвечающий за передачу определенной команды и файлов `Invoker`-у, указанных при его создании. Также обеспечивает передачу `InvokerReport` подписавшимся объектам.

#### Атрибуты

- `command` - Команда, запускающая необходимый файл. Команда содержит информацию об инвокерах, выполняющих другие части команды.
- `files` - Опциональный список мест расположений файлов относительно рабочей директории сайта, которые необходимо скопировать в локальную среду (подразумевается, что все файлы будут приспособлены к хранению в одной директории).
- `preserve_files` - Опциональный список из путей к файлам относительно директории запуска программы (создаётся `InvokerEnvirnoment`), которые будут созданы во время выполнения и сохранены.
- `label` - опциональное наименование конкретного инвокера для идентификации запускающим кодом связанный с ним `InvokerReport` и `InvokerProcess`.
- `report_callback` - Опциональная вызываемая функция, получающая аргумент `InvokerReport`.
- `process_callback` - Опциональная вызываемая функция, получающая аргумент `InvokerProcess`.
- `process` - объект `InvokerProcess`.

#### Публичные методы

- `__init__(self, command, files=None, preserve_files=None, report_callback=None, process_callback=None)`
    -  Сохранение параметров команды, файлов, сохранения файлов и callback в себя до момента запуска.

- `run(self, invoker)` `InvokerMultiRequest` использует этот метод при запуске содержащихся объектов `InvokerRequest`.
    
    1. `InvokerRequest` запускает метод `run` предоставленного `Invoker` с сохраненными ранее параметрами и передаёт в него `notify` как `callback`. Сохраняет `InvokerProcess` в self.process. Запускает `process_callback` с аргументом `InvokerProcess`.
- `notify(self, report)` Запускает `report_callback` с аргументом `report`.

#### Взаимодействие:
- `InvokerMultiRequest` запускает `InvokerRequest.run(Invoker)` с выданным для его выполнения `Invoker`.
- `InvokerRequest.notify(report)` возвращает своему предку - `InvokerMultiRequest`, `report`, полученный от `Invoker`, использованного для запуска команды.
- `InvokerRequest.notify_process(report)` возвращает своему предку - `InvokerMultiRequest`, `process`, полученный от `Invoker`, использованного для запуска команды.
- `InvokerRequest` запускает `Invoker` со всеми сохранёнными до этого параметрами.