# ManagedTask Documentation (Russian)

## Обзор

`ManagedTask` - это класс, который предоставляет возможность выполнять и управлять асинхронными задачами в PHP с использованием PeachPie. Он поддерживает продолжение задач, паузу, возобновление и отмену. Эта документация объясняет, как использовать `ManagedTask` в ваших PHP приложениях, с подробными объяснениями и примерами.

## Класс: `ManagedTask`

### Свойства

- **Id**: `int` - Получает уникальный идентификатор задачи.
- **Status**: `TaskStatus` - Получает текущий статус задачи.
- **IsCompleted**: `bool` - Указывает, завершена ли задача.
- **IsCanceled**: `bool` - Указывает, была ли задача отменена.
- **IsCompletedSuccessfully**: `bool` - Указывает, завершена ли задача успешно.
- **IsFaulted**: `bool` - Указывает, произошла ли ошибка в задаче.
- **IsPaused**: `bool` - Указывает, приостановлена ли задача.
- **IsStarted**: `bool` - Указывает, запущена ли задача.

### События

- **Completed**: `event(EventHandler<ManagedTaskEventArgs>)` - Возникает, когда задача завершена.

### Методы

#### Конструктор

```php
public function __construct(callable $callable)
```
Инициализирует новый экземпляр класса ManagedTask.

- **$callable**: callable - PHP callable для выполнения в качестве задачи.

#### Start

```php
public function Start();
```
Запускает задачу.

