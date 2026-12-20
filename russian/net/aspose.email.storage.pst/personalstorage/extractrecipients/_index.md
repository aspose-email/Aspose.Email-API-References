---
title: "PersonalStorage.ExtractRecipients"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Считывает получателей сообщения без загрузки всего сообщения"
type: docs
weight: 230
url: /ru/net/aspose.email.storage.pst/personalstorage/extractrecipients/
---
## ExtractRecipients(MessageInfo) {#extractrecipients}

Читает получателей сообщения без загрузки всего сообщения.

```csharp
public MapiRecipientCollection ExtractRecipients(MessageInfo messageInfo)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageInfo | MessageInfo | Сообщение. |

### Возвращаемое значение

Коллекция [`MapiRecipientCollection`](../../../aspose.email.mapi/mapirecipientcollection/), представляющая набор получателей.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *messageInfo* равно `null`. |
| InvalidOperationException | Идентификатор записи *messageInfo* пустой. |

### См. также

* class [MapiRecipientCollection](../../../aspose.email.mapi/mapirecipientcollection/)
* class [MessageInfo](../../messageinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## ExtractRecipients(string) {#extractrecipients_1}

Читает получателей сообщения без загрузки всего сообщения.

```csharp
public MapiRecipientCollection ExtractRecipients(string entryId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | String | entry ID сообщения. |

### Возвращаемое значение

Коллекция [`MapiRecipientCollection`](../../../aspose.email.mapi/mapirecipientcollection/), представляющая набор получателей.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *entryId* равно `null` или пустой. |
| InvalidOperationException | *entryId* недействителен. |

### См. также

* class [MapiRecipientCollection](../../../aspose.email.mapi/mapirecipientcollection/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


