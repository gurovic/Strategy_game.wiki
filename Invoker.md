# Invoker
Класс, отвечающий за запуск команды в изолированной среде.

## Атрибуты	
- `status` - значение из `InvokerStatus` (по дефолту FREE)
- `environment` - подкласс `InvokerEnvironment` (если в настройках используется параметр `USE_DOCKER`, то это `DockerEnvironment`, иначе `NormalEnvironment`), в который аргументом передаётся метод `notify` от `Invoker`.
- `callback_free_myself` - указатель на функцию, являющуюся методом free у InvokerPool можно запустить как `self.callback_free_myself(self)`.
- `_callback` - функция, получающая параметр `InvokerReport`

## Методы
- `__init__(self)` - заполняет аттрибуты стандартными значениями.
- `run(self, command, files=None, preserve_files=None, timelimit=None, label=None, callback=None) -> InvokerProcess` - метод, отвечающий за запуск `environment.launch` с параметрами command, список `File` подгруженных из files, preserve_files, timelimit и label. Назначает в атрибут `_callback` полученный параметр `callback`. Возвращает `InvokerProcess`.
- `notify(self, result)` - получает `RunResult`, вызывает `make_report` и передаёт полученный `InvokerReport` в `send_report`.
- `make_report(self, result) -> InvokerReport` - метод, отвечающий за генерацию из `RunResult` объекта модели `InvokerReport`.
- `send_report(self, report)` - метод, отвечающий за отправку report на callback, если таковой присутствует. После отправки назначает None в `_callback`.

-----

# InvokerStatus
Enum, содержащий два статуса для `Invoker`:
- FREE
- WORKING

-----

# RunResult
Датакласс, хранящий в себе результат запуска команды в 'envirnoment'.

## Атрибуты
- `label` - опциональное наименование `InvokerRequest`.

- `command` - запущенная команда.
- `output` - лог выполнения программы.
- `exit_code` - код завершения программы.

- `time_start` - время запуска.
- `time_end` - время завершения.

- `timelimit` - лимит времени.
- `exceeded_timelimit` - вышел ли запуск за лимит.

- `input_files` - входные файлы.
- `preserved_files` - выходные файлы.

-----

# InvokerProcess
Абстрактный класс, хранящий в себе процесс запущенной команды и отвечающий за коммуникацию её с другими классами.

## Атрибуты
- `label` - опциональное наименование `InvokerRequest`.
- `callback` - функция, вызываемая по завершению процесса и получающая на вход `RunResult`.
- `_run_result` - `RunResult` процесса, устанавливается по завершению программы.
- `stdin` - буфер с методом `write` процесса.
- `stdout` - буфер с методом `read` процесса.

## Методы
- `__init__(self, *args, label=None, callback=None, **kwargs)` - вызывает инициализирующую функцию у `super` класса, а также сохраняет `label` и `callback`, запуская для него метод `register_callback`.
- `register_callback(self, callback)` - запускает метод `_wait_for_end` метод в потоке `Thread` и передаёт параметр self.
- `wait(self)` - метод, отвечающий за ожидание завершения процесса.
- `communicate(self, input)` - получает на вход текстовый ввод, отправляет его на stdin процесса и ожидает stdout.
- `__wait_for_end(self)` - метод проверяет процесс на выполнение через `wait` (также отслеживает ошибку `TimeoutExpired`) и по завершению выполняет метод `send_result`.
- `send_result(self)` - отправляет результат на `callback`
- `run_result` - property, хранящий в `_run_result` объект `RunResult`. Если `_run_result` не назначен, а программа завершилась, то генерирует `RunResult` и присваивает его атрибуту. В противном случае возвращает None.
- `communicate(input=None)` - получает текстовую информацию и возвращает объект выходных данных и ошибок с методом `read`.

-----

# NormalProcess
Подкласс `subprocess.Popen` и `InvokerProcess`, отслеживающий собственное выполнение и вызывающий `callback` по завершению.

## Методы
- `__init__(self, *args, callback=None, **kwargs)` - вызывает инициализирующую функцию у `super` класса, а также сохраняет `callback` и запускает метод `register_callback`.
- `register_callback(self, callback)` - запускает метод `_wait_for_end` метод в потоке `Thread` и передаёт параметр self.
- `__wait_for_end(self)` - метод проверяет процесс на выполнение через `wait` (также отслеживает ошибку `TimeourExpired`) и по завершению выполняет метод `send_result`.
- `send_result(self)` - отправляет результат на `callback`
- `run_result` - property, хранящий в `_run_result` объект `RunResult`. Если `_run_result` не назначен, а программа завершилась, то генерирует `RunResult` и присваивает его атрибуту. В противном случае возвращает None.

-----

# InvokerEnvironment
Абстрактный класс, определяющий методы запуска программ в изолированной среде.

## Атрибуты
- `callback` - метод `Invoker.notify`. Должна принимать аргументом `RunResult`.

## Методы
- `launch(self, command, file_system=None, preserve_files=None, timelimit=None)` - абстрактный метод запуска программы. Возвращает `InvokerProcess`.

-----

# NormalEnvironment
Подкласс `InvokerEnvironment`, запускающий программу во временной директории. 

**!!!Не гарантирует безопасность выполнения!!!**

## Методы
- `initialize_workdir(file_system=None)` - создаёт временную рабочую директорию и размещает в ней переданные файлы (если они есть).
- `launch(self, command, file_system=None, preserve_files=None, timelimit=None)` - запускает команду в рабочей директории. Возвращает `NormalProcess`.

-----

# DockerEnvironment
Подкласс `InvokerEnvironment`, запускающий программу в контейнере Docker.

**Пока не готов.**