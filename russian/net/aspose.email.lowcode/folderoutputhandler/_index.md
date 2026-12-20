---
title: "Класс FolderOutputHandler"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.LowCode.FolderOutputHandler class. Реализация IOutputHandler, которая записывает потоки вывода в файлы в указанной папке"
type: docs
weight: 16560
url: /ru/net/aspose.email.lowcode/folderoutputhandler/
---
## FolderOutputHandler class

Реализация [`IOutputHandler`](../ioutputhandler/), которая записывает потоки вывода в файлы в указанной папке.

```csharp
public class FolderOutputHandler : IOutputHandler
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [FolderOutputHandler](folderoutputhandler/)(string) | Инициализирует новый экземпляр класса `FolderOutputHandler` с указанным путём к папке вывода. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Path](../../aspose.email.lowcode/folderoutputhandler/path/) { get; set; } | Получает или задаёт путь к целевой папке, в которую будут записываться файлы вывода. |

## Методы

| Имя | Описание |
| --- | --- |
| [AddOutputStream](../../aspose.email.lowcode/folderoutputhandler/addoutputstream/#addoutputstream_1)(string, Action&lt;Stream&gt;) |  |
| [AddOutputStream](../../aspose.email.lowcode/folderoutputhandler/addoutputstream/#addoutputstream)(string, Func&lt;Stream, Task&gt;) |  |

## Примеры

Пример использования:

```csharp
var outputHandler = new FolderOutputHandler("C:\\Output");
await outputHandler.AddOutputStream("example.txt", async stream =>
{
    using var writer = new StreamWriter(stream);
    await writer.WriteLineAsync("Hello from async!");
});

outputHandler.AddOutputStream("example_sync.txt", stream =>
{
    using var writer = new StreamWriter(stream);
    writer.WriteLine("Hello from sync!");
});
```

### См. также

* interface [IOutputHandler](../ioutputhandler/)
* namespace [Aspose.Email.LowCode](../../aspose.email.lowcode/)
* assembly [Aspose.Email](../../)


