---
title: "FolderInfo.UpdateMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод FolderInfo. Обновляет сообщение с указанным идентификатором записи"
type: docs
weight: 380
url: /ru/net/aspose.email.storage.pst/folderinfo/updatemessage/
---
## FolderInfo.UpdateMessage method

Обновляет сообщение с указанным идентификатором записи.

```csharp
public void UpdateMessage(string entryId, MapiMessageItemBase updatedMessage)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | String | Идентификатор записи сообщения для обновления. |
| updatedMessage | MapiMessageItemBase | Сообщение с новым содержимым. |

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |
| InvalidOperationException | PST открыт только для чтения. |
| ArgumentNullException | *entryId* равно `null` или пустой. |
| ArgumentNullException | *updatedMessage* равно `null`. |
| InvalidOperationException | *entryId* недействителен. |
| NotImplementedException | Файл является OST Outlook 2013 или более новой версии, который этот метод не может редактировать. |

### См. также

* class [MapiMessageItemBase](../../../aspose.email.mapi/mapimessageitembase/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


