---
title: "FolderInfo.AddMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод FolderInfo. Добавляет сообщение в папку"
type: docs
weight: 150
url: /ru/net/aspose.email.storage.pst/folderinfo/addmessage/
---
## FolderInfo.AddMessage method

Добавляет сообщение в папку.

```csharp
public string AddMessage(MapiMessage message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MapiMessage | Сообщение для добавления. |

### Возвращаемое значение

Идентификатор записи добавленного сообщения.

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |
| ArgumentNullException | *message* равно `null`. |
| InvalidOperationException | PST открыт только для чтения. |
| NotImplementedException | Файл является OST Outlook 2013 или более новой версии, который этот метод не может редактировать. |

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


