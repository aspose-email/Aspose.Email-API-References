---
title: "MapiMessage.DestroyAttachments"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiMessage. Удаляет все вложения из файла MSG и перезаписывает файл. Вложения не читаются, что быстрее, чем RemoveAttachments"
type: docs
weight: 460
url: /ru/net/aspose.email.mapi/mapimessage/destroyattachments/
---
## MapiMessage.DestroyAttachments method

Удаляет все вложения из файла MSG и перезаписывает файл. Вложения не читаются, что быстрее, чем [`RemoveAttachments`](../removeattachments/).

```csharp
public static void DestroyAttachments(string path)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| path | String | Путь к файлу MSG. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *path* равен `null`. |
| ArgumentException | *path* пустой. |

## Примеры

Этот пример удаляет вложения из файла MSG без их чтения.

[C#]

```csharp
MapiMessage.DestroyAttachments(@"c:\messages\message.msg");
```

[Visual Basic]

```csharp
MapiMessage.DestroyAttachments("c:\messages\message.msg")
```

### См. также

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


