---
title: "PersonalStorage.DeleteItem"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Удаляет сообщение или папку по её entry ID."
type: docs
weight: 170
url: /ru/net/aspose.email.storage.pst/personalstorage/deleteitem/
---
## PersonalStorage.DeleteItem method

Удаляет сообщение или папку по её идентификатору записи.

```csharp
public void DeleteItem(string entryId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | String | Идентификатор entry ID элемента, который нужно удалить. |

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |
| ArgumentNullException | *entryId* равен `null`. |
| InvalidOperationException | *entryId* указывает корневую папку, которую нельзя удалить. |

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


