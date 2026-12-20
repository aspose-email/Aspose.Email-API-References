---
title: "MapiMessage.RemoveAttachments"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiMessage. Удаляет все вложения из файла MSG, перезаписывает файл и возвращает удалённые вложения."
type: docs
weight: 490
url: /ru/net/aspose.email.mapi/mapimessage/removeattachments/
---
## MapiMessage.RemoveAttachments method

Удаляет все вложения из файла MSG, перезаписывает файл и возвращает удалённые вложения.

```csharp
public static MapiAttachmentCollection RemoveAttachments(string path)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| path | String | Путь к файлу MSG. |

### Возвращаемое значение

Удалённые вложения.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *path* равен `null`. |
| ArgumentException | *path* пустой. |

## Примеры

Этот пример удаляет вложения из файла MSG и сохраняет их на диск.

[C#]

```csharp
MapiAttachmentCollection attachments = MapiMessage.RemoveAttachments(@"c:\messages\message.msg");

foreach (MapiAttachment attachment in attachments)
{
    Console.WriteLine("Attachment: " + attachment.LongFileName);
    attachment.Save(Path.Combine(@"c:\attachments", attachment.LongFileName));
}
```

[Visual Basic]

```csharp
Dim attachments As MapiAttachmentCollection = MapiMessage.RemoveAttachments("c:\messages\message.msg")

For Each attachment As MapiAttachment In attachments
    Console.WriteLine("Attachment: " + attachment.LongFileName)
    attachment.Save(Path.Combine("c:\attachments", attachment.LongFileName))
Next
```

### См. также

* class [MapiAttachmentCollection](../../mapiattachmentcollection/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


