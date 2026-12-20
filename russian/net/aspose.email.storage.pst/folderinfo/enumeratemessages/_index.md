---
title: "FolderInfo.EnumerateMessages"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод FolderInfo. Получает объекты MessageInfo из папки"
type: docs
weight: 260
url: /ru/net/aspose.email.storage.pst/folderinfo/enumeratemessages/
---
## EnumerateMessages() {#enumeratemessages}

Получает объекты [`MessageInfo`](../../messageinfo/) из папки.

```csharp
public IEnumerable<MessageInfo> EnumerateMessages()
```

### Возвращаемое значение

Перечисляемая коллекция всех объектов [`MessageInfo`](../../messageinfo/) в папке, исключая элементы информации, связанной с папкой (FAI).

## Замечания

Используйте этот метод для перебора всех сообщений в папке без применения каких-либо фильтров или ограничений. Элементы информации, связанной с папкой (FAI), такие как скрытые метаданные или элементы конфигурации, не включаются в возвращаемую коллекцию.

### См. также

* class [MessageInfo](../../messageinfo/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(MailQuery) {#enumeratemessages_2}

Получает коллекцию объектов [`MessageInfo`](../../messageinfo/), соответствующих указанному запросу.

```csharp
public IEnumerable<MessageInfo> EnumerateMessages(MailQuery mailQuery)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mailQuery | MailQuery | Критерии запроса, используемые для фильтрации сообщений. |

### Возвращаемое значение

Перечисляемая коллекция объектов [`MessageInfo`](../../messageinfo/), соответствующих запросу.

## Замечания

Используйте этот метод для получения сообщений, удовлетворяющих определённым условиям, таким как отправитель, тема или диапазон дат, как определено в *mailQuery*.

### См. также

* class [MessageInfo](../../messageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(MessageKind) {#enumeratemessages_1}

Получает коллекцию объектов [`MessageInfo`](../../messageinfo/) указанного типа.

```csharp
public IEnumerable<MessageInfo> EnumerateMessages(MessageKind kind)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| kind | MessageKind | Тип элементов для получения, например обычные сообщения или элементы информации, связанной с папкой. |

### Возвращаемое значение

Перечисляемая коллекция объектов [`MessageInfo`](../../messageinfo/) указанного типа.

## Замечания

Используйте этот метод для фильтрации элементов по их типу, например для различения сообщений и элементов информации, связанной с папкой.

### См. также

* class [MessageInfo](../../messageinfo/)
* enum [MessageKind](../../messagekind/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(int, int) {#enumeratemessages_3}

Получает коллекцию объектов [`MessageInfo`](../../messageinfo/), начиная с определённого индекса и ограниченную заданным количеством.

```csharp
public IEnumerable<MessageInfo> EnumerateMessages(int startIndex, int count)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| startIndex | Int32 | Нулевой индекс первого сообщения для получения. |
| количество | Int32 | Максимальное количество сообщений для получения. Если установлено `-1`, получает все сообщения, начиная с указанного *startIndex*. |

### Возвращаемое значение

Перечисляемая коллекция объектов [`MessageInfo`](../../messageinfo/), начинающаяся с указанного индекса.

## Замечания

Используйте этот метод для получения подмножества сообщений из папки, что полезно при постраничном получении или сценариях, требующих контролируемой обработки сообщений. Когда *count* установлен в `-1`, возвращаются все сообщения от *startIndex* до конца папки.

## Примеры

В этом примере большая папка читается страницами по 100 сообщений.

[C#]

```csharp
using (var pst = PersonalStorage.FromFile("archive.pst"))
{
    var inbox = pst.GetPredefinedFolder(StandardIpmFolder.Inbox);
    const int pageSize = 100;

    for (int start = 0; start < inbox.ContentCount; start += pageSize)
    {
        foreach (var messageInfo in inbox.EnumerateMessages(start, pageSize))
        {
            Console.WriteLine(messageInfo.Subject);
        }
    }
}
```

[Visual Basic]

```csharp
Using pst As PersonalStorage = PersonalStorage.FromFile("archive.pst")
    Dim inbox As FolderInfo = pst.GetPredefinedFolder(StandardIpmFolder.Inbox)
    Const pageSize As Integer = 100

    For start As Integer = 0 To inbox.ContentCount - 1 Step pageSize
        For Each messageInfo As MessageInfo In inbox.EnumerateMessages(start, pageSize)
            Console.WriteLine(messageInfo.Subject)
        Next
    Next
End Using
```

### См. также

* class [MessageInfo](../../messageinfo/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


