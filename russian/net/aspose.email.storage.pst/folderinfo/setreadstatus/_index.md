---
title: "FolderInfo.SetReadStatus"
second_title: "Aspose.Email для .NET справка по API"
description: "FolderInfo метод. Устанавливает или сбрасывает статус Прочитано для указанных сообщений в файле PST."
type: docs
weight: 370
url: /ru/net/aspose.email.storage.pst/folderinfo/setreadstatus/
---
## FolderInfo.SetReadStatus method

Устанавливает или сбрасывает статус `Read` для указанных сообщений в файле PST.

```csharp
public void SetReadStatus(IList<string> messageEntryIds, bool isRead)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageEntryIds | IList`1 | Список идентификаторов записей сообщений, которые определяют сообщения, статус прочтения которых следует обновить. |
| isRead | Boolean | `true` — пометить сообщения как прочитанные; `false` — пометить сообщения как непрочитанные. |

## Замечания

Этот метод обновляет состояние прочитано/непрочитано существующих сообщений без изменения их содержимого или других свойств сообщения.

### См. также

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


