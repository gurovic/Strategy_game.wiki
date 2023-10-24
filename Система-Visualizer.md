# Назначение

Мне как разработчику игр нужна система визуализации Game, для которой можно будет легко подключать визуализацию игрового процесса.

Мне как автору игр нужна система, для визуализации работы моих Strategy в Battle.

Мне как пользователю сайта нужна возможность просматривать прошедшие игры.

# Models

## Visualizer
Модель ORM для хранения пользовательского визуализатора.

### Аттрибуты

- `source` - исходный код Visualizer
- `assets` - Asset'ы

## Asset
Модель ORM для хранения ассетов для визуализатора.

### Аттрибуты

- `name` - название Asset
- `file` - исходный файл Asset
- `visualizer` - foreignkey для Vizualizer

## Visualization
Модель ORM для хранения готовых визуализаций.

### Аттрибуты

- `visualizer` - foreignkey для Vizualizer
- `battle` - foreignkey для Battle
- `frame` - список Frame
- `date` - время создания

## Frame
Модель ORM для хранения одного кадра визуализации.

### Аттрибуты

- `image` - картинка
- `postion` - позиция картинки в визуализации
- `visualization` - foreignkey для Visualization

# Classes

## VisualizerRunner
Класс, запускающий Visualizer для конкретного Battle.

### Атрибуты
- visualizer - объект Visualizer

### Методы
- `__init__(self, visualizer: Visualizer)`
- `handle(self, battle: Battle)` - получает на вход Battle и отправляет на выполнение инвокером: создаёт InvokerRequest с параметром preserve_files=True (сохраняет файлы после выполнения), передаёт запрос на Invoker, подключает на оповещение notify.
- `notify(self, report: InvokerReport)` - получает оповещение по итогам выполнения запуска визуализатора, сохраняет сгенерированный результат (файлы картинок каждого хода игры, созданные Visualizer) в Visualization.

### Взаимодействует с
- `Visualizer`
- `Visualisation`
- `Battle`
- Система `Invoker`

# Views

## VisualisationView
View, которая возвращает Visualization (список Frame со ссылками на их медиа файлы) для Battle. Если его нет, то создаёт новый через VisualizerRunner.

Я как пользователь, хочу иметь возможность посмотреть визуализацию сражения стратегий.

---

![Image](https://github.com/gurovic/Strategy_game/assets/37803357/63c0bb57-f84e-4dad-b859-467aa48d6d33)
