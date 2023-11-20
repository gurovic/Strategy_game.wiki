# Invoker
Класс, отвечающий за запуск команды в изолированной среде.

## Атрибуты	
- `status` - значение из `InvokerStatus` (по дефолту FREE)
- `environment` - подкласс `InvokerEnvironment` (если в настройках используется параметр `USE_DOCKER`, то это `DockerEnvironment`, иначе `NormalEnvironment`)
- `callback_free_myself` - указатель на функцию, являющуюся методом free у InvokerPool можно запустить как `self.callback_free_myself(self)`.

## Методы
- `__init__(self)` - заполняет аттрибуты стандартными значениями.
- `run(self, command, files=None, preserve_files=None, timelimit=None, callback=None)` - метод, отвечающий за запуск `environment.launch` с параметрами command, filesystem (создаётся из files), preserve_files и timelimit. По выполнению запуска генерирует репорт и отправляет его на callback.
- `make_report(self, result) -> InvokerReport` - метод, отвечающая за генерацию из `RunResult` объекта модели `InvokerReport`.
- `send_report(self, report, callback=None)` - метод, отвечающая за отправку report на callback, если таковой присутствует.

-----

# InvokerStatus
Enum, содержащий два статуса для `Invoker`:
- FREE
- WORKING

-----

# RunResult
Датакласс, хранящий в себе результат запуска команды в 'envirnoment'.

## Атрибуты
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

# InvokerEnvironment
Абстрактный класс, определяющий методы запуска программ в изолированной среде.

## Методы
- `launch(self, command, file_system=None, preserve_files=None, timelimit=None)` - абстрактный метод запуска программы.

-----

# NormalEnvironment
Подкласс `InvokerEnvironment`, запускающий программу во временной директории. 

**!!!Не гарантирует безопасность выполнения!!!**

## Методы
- `initialize_workdir(file_system=None)` - создаёт временную рабочую директорию и размещает в ней переданные файлы (если они есть).
- `launch(self, command, file_system=None, preserve_files=None, timelimit=None)` - запускает команду в рабочей директории.

-----

# DockerEnvironment
Подкласс `InvokerEnvironment`, запускающий программу в контейнере Docker.

**Пока не готов.**