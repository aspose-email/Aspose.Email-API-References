---
title: "FolderInfo.DeleteChildItems"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод FolderInfo. Удаляет указанные сообщения в папке"
type: docs
weight: 220
url: /ru/net/aspose.email.storage.pst/folderinfo/deletechilditems/
---
## FolderInfo.DeleteChildItems method

Удаляет указанные сообщения папки.

```csharp
public void DeleteChildItems(IEnumerable<string> entryIdCollection)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| entryIdCollection | IEnumerable`1 | Идентификаторы записей сообщений, которые нужно удалить. |

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | PST открыт только для чтения. |
| InvalidOperationException | Элемент не принадлежит этой папке или не может быть удалён, например, папка поиска или папка Удалённые элементы, либо идентификатор записи недействителен. |
| ArgumentNullException | *entryIdCollection* равно `null`. |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |

### См. также

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


