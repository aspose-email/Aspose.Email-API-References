---
title: "FolderInfo.AddMessages"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод FolderInfo. Добавляет сообщения в папку пакетно, что быстрее, чем добавлять их по одному"
type: docs
weight: 160
url: /ru/net/aspose.email.storage.pst/folderinfo/addmessages/
---
## FolderInfo.AddMessages method

Добавляет сообщения в папку пакетно, что быстрее, чем добавлять их по одному.

```csharp
public void AddMessages(IEnumerable<MapiMessage> messages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| сообщения | IEnumerable`1 | Сообщения для добавления. |

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |

## Замечания

Событие `MessageAdded` вызывается для каждого добавленного сообщения и предоставляет его идентификатор записи.

## Примеры

В этом примере добавляются все файлы .msg из каталога во Входящие и выводится идентификатор записи каждого добавленного сообщения.

[C#]

```csharp
using (var pst = PersonalStorage.FromFile("archive.pst"))
{
    var inbox = pst.GetPredefinedFolder(StandardIpmFolder.Inbox);

    // Вызывается один раз для каждого сообщения, добавленного пакетно
    inbox.MessageAdded += (sender, e) => Console.WriteLine($"Added {e.EntryId}");

    // Сообщения загружаются по одному, пока папка их обрабатывает
    var messages = Directory.EnumerateFiles(@"C:\Messages", "*.msg")
        .Select(path => MapiMessage.Load(path));

    inbox.AddMessages(messages);
}
```

[Visual Basic]

```csharp
Using pst As PersonalStorage = PersonalStorage.FromFile("archive.pst")
    Dim inbox As FolderInfo = pst.GetPredefinedFolder(StandardIpmFolder.Inbox)

    ' Called once for every message added in bulk
    AddHandler inbox.MessageAdded, Sub(sender, e) Console.WriteLine($"Added {e.EntryId}")

    ' Messages are loaded one at a time while the folder consumes them
    Dim messages = Directory.EnumerateFiles("C:\Messages", "*.msg") _
        .Select(Function(path) MapiMessage.Load(path))

    inbox.AddMessages(messages)
End Using
```

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


