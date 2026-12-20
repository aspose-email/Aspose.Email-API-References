---
title: "FolderInfo.DeleteChildItem"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод FolderInfo. Удаляет сообщение или подпапку этой папки по её идентификатору entry ID."
type: docs
weight: 210
url: /ru/net/aspose.email.storage.pst/folderinfo/deletechilditem/
---
## FolderInfo.DeleteChildItem method

Удаляет сообщение или подпапку этой папки по её идентификатору записи.

```csharp
public void DeleteChildItem(byte[] entryId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | Byte[] | Идентификатор entry ID элемента, который нужно удалить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *entryId* равен `null`. |
| InvalidOperationException | Элемент не принадлежит этой папке или не может быть удалён, либо *entryId* недействителен. |
| InvalidOperationException | PST открыт только для чтения. |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |

## Замечания

Элемент должен быть непосредственным дочерним элементом этой папки.

### См. также

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


