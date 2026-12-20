---
title: "PersonalStorage.FindSubfolders"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Находит идентификаторы записей подпапок папки. Используйте его для чтения повреждённого PST, когда FolderInfo.GetSubFolders и FolderInfo.EnumerateFolders бросают исключение"
type: docs
weight: 270
url: /ru/net/aspose.email.storage.pst/personalstorage/findsubfolders/
---
## PersonalStorage.FindSubfolders method

Находит идентификаторы записей подпапок папки. Используйте его для чтения повреждённого PST, когда `FolderInfo.GetSubFolders` и `FolderInfo.EnumerateFolders` вызывают исключение.

```csharp
public IList<string> FindSubfolders(string parentEntryId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| parentEntryId | String | Идентификатор записи папки. |

### Возвращаемое значение

Идентификаторы записей подпапок.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *parentEntryId* равно `null` или пустой. |

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


