---
title: "Интерфейс IOutputHandler"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.LowCode.IOutputHandler interface. Определяет интерфейс для обработки потоков вывода по имени. Реализации могут записывать в файлы, память или другие места назначения"
type: docs
weight: 16570
url: /ru/net/aspose.email.lowcode/ioutputhandler/
---
## IOutputHandler interface

Определяет интерфейс для обработки выходных потоков по имени. Реализации могут записывать в файлы, память или другие назначения.

```csharp
public interface IOutputHandler
```

## Методы

| Имя | Описание |
| --- | --- |
| [AddOutputStream](../../aspose.email.lowcode/ioutputhandler/addoutputstream/#addoutputstream_1)(string, Action&lt;Stream&gt;) | Добавляет именованный поток вывода, используя синхронное действие записи. |
| [AddOutputStream](../../aspose.email.lowcode/ioutputhandler/addoutputstream/#addoutputstream)(string, Func&lt;Stream, Task&gt;) | Добавляет именованный поток вывода, используя асинхронное действие записи. |

## Замечания

Для реализации на основе файлов см. [`FolderOutputHandler`](../folderoutputhandler/).

## Примеры

Пример использования с файловым обработчиком:

```csharp
IOutputHandler handler = new FolderOutputHandler("C:\\Output");
await handler.AddOutputStream("example.txt", async stream =>
{
    using var writer = new StreamWriter(stream);
    await writer.WriteLineAsync("Example text");
});
```

### См. также

* namespace [Aspose.Email.LowCode](../../aspose.email.lowcode/)
* assembly [Aspose.Email](../../)


