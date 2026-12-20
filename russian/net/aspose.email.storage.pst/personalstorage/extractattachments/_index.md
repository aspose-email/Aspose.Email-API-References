---
title: "PersonalStorage.ExtractAttachments"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Читает вложения сообщения без загрузки всего сообщения."
type: docs
weight: 200
url: /ru/net/aspose.email.storage.pst/personalstorage/extractattachments/
---
## ExtractAttachments(MessageInfo) {#extractattachments}

Читает вложения сообщения без загрузки всего сообщения.

```csharp
public MapiAttachmentCollection ExtractAttachments(MessageInfo messageInfo)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageInfo | MessageInfo | Сообщение. |

### Возвращаемое значение

[`MapiAttachmentCollection`](../../../aspose.email.mapi/mapiattachmentcollection/) представляет собой коллекцию вложений.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *messageInfo* равно `null`. |
| InvalidOperationException | Идентификатор записи *messageInfo* пустой. |

### См. также

* class [MapiAttachmentCollection](../../../aspose.email.mapi/mapiattachmentcollection/)
* class [MessageInfo](../../messageinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## ExtractAttachments(string) {#extractattachments_1}

Читает вложения сообщения без загрузки всего сообщения.

```csharp
public MapiAttachmentCollection ExtractAttachments(string entryId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | String | entry ID сообщения. |

### Возвращаемое значение

[`MapiAttachmentCollection`](../../../aspose.email.mapi/mapiattachmentcollection/) представляет собой коллекцию вложений.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *entryId* равно `null` или пустой. |
| InvalidOperationException | *entryId* недействителен. |

### См. также

* class [MapiAttachmentCollection](../../../aspose.email.mapi/mapiattachmentcollection/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


