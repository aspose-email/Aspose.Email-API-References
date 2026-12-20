---
title: "PersonalStorage.FindMessages"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Находит идентификаторы записей сообщений папки. Используйте его для чтения повреждённого PST, когда FolderInfo.GetContents и FolderInfo.EnumerateMessages вызывают исключение"
type: docs
weight: 260
url: /ru/net/aspose.email.storage.pst/personalstorage/findmessages/
---
## PersonalStorage.FindMessages method

Находит идентификаторы записей сообщений папки. Используйте его для чтения повреждённого PST, когда `FolderInfo.GetContents` и `FolderInfo.EnumerateMessages` вызывают исключение.

```csharp
public IList<string> FindMessages(string parentEntryId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| parentEntryId | String | Идентификатор записи папки. |

### Возвращаемое значение

Идентификаторы записей сообщений.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *parentEntryId* равно `null` или пустой. |

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


