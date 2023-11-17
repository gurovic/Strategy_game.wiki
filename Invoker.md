# Invoker
Класс, отвечающий за запуск команды в изолированной среде.

## Атрибуты	
- `status` - значение из `InvokerStatus` (по дефолту FREE)
- `environment` - подкласс `InvokerEnvironment` (если в настройках используется параметр `USE_DOCKER`, то это `DockerEnvironment`, иначе `NormalEnvironment`)

## Методы
- `__init__(self)` - заполняет аттрибуты стандартными значениями.
- `run(self, command, files=None, preserve_files=None, timelimit=None, callback=None)` - метод, отвечающий за запуск `environment.launch` с параметрами command, filesystem (создаётся из files), preserve_files и timelimit. По выполнению запуска генерирует репорт и отправляет его на callback.
- `make_report(self, result) -> InvokerReport` - метод, отвечающая за генерацию из `RunResult` объекта модели `InvokerReport`.
- `send_report(self, report, callback=None)` - метод, отвечающая за отправку report на callback, если таковой присутствует.

-----

# InvokerStatus
Enum, содержащий два статуса для 'Invoker':
- FREE
- WORKING
