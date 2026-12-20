---
title: "PersonalStorage.ChangeMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "PersonalStorage method. Изменяет свойства сообщения"
type: docs
weight: 140
url: /ru/net/aspose.email.storage.pst/personalstorage/changemessage/
---
## PersonalStorage.ChangeMessage method

Изменяет свойства сообщения.

```csharp
public void ChangeMessage(string entryId, MapiPropertyCollection updatedProperties)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | String | entry ID сообщения. |
| updatedProperties | MapiPropertyCollection | Свойства для установки. |

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |
| InvalidOperationException | PST открыт только для чтения. |
| ArgumentNullException | *entryId* равно `null` или пустой. |
| ArgumentNullException | *updatedProperties* равно `null`. |
| InvalidOperationException | *entryId* недействителен. |

### См. также

* class [MapiPropertyCollection](../../../aspose.email.mapi/mapipropertycollection/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


