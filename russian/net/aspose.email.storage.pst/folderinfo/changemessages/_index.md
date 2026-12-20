---
title: "FolderInfo.ChangeMessages"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод FolderInfo. Устанавливает указанные свойства для заданных сообщений в папке"
type: docs
weight: 200
url: /ru/net/aspose.email.storage.pst/folderinfo/changemessages/
---
## ChangeMessages(IEnumerable&lt;string&gt;, MapiPropertyCollection) {#changemessages_1}

Устанавливает указанные свойства для заданных сообщений папки.

```csharp
public void ChangeMessages(IEnumerable<string> entryIdCollection, 
    MapiPropertyCollection updatedProperties)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| entryIdCollection | IEnumerable`1 | Идентификаторы записей сообщений для изменения. |
| updatedProperties | MapiPropertyCollection | Свойства для установки. |

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |
| InvalidOperationException | PST открыт только для чтения. |
| ArgumentNullException | *entryIdCollection* равно `null`. |
| ArgumentNullException | *updatedProperties* равно `null`. |
| InvalidOperationException | Идентификатор записи в *entryIdCollection* недействителен. |

### См. также

* class [MapiPropertyCollection](../../../aspose.email.mapi/mapipropertycollection/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## ChangeMessages(MapiPropertyCollection) {#changemessages}

Устанавливает указанные свойства для всех сообщений папки.

```csharp
public void ChangeMessages(MapiPropertyCollection updatedProperties)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| updatedProperties | MapiPropertyCollection | Свойства для установки. |

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |
| InvalidOperationException | PST открыт только для чтения. |
| ArgumentNullException | *updatedProperties* равно `null`. |

### См. также

* class [MapiPropertyCollection](../../../aspose.email.mapi/mapipropertycollection/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


