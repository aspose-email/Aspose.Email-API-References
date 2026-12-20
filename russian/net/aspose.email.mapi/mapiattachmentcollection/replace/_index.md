---
title: "MapiAttachmentCollection.Replace"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiAttachmentCollection. Заменяет вложение в указанной позиции встроенным сообщением."
type: docs
weight: 70
url: /ru/net/aspose.email.mapi/mapiattachmentcollection/replace/
---
## MapiAttachmentCollection.Replace method

Заменяет вложение в указанной позиции на вложенное сообщение.

```csharp
public void Replace(int index, string name, MapiMessage msg)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| индекс | Int32 | Нулевой индекс позиции вложения, которое нужно заменить. |
| name | String | Имя нового вложения. |
| msg | MapiMessage | Сообщение для вложения. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *msg* равен `null`. |

### См. также

* class [MapiMessage](../../mapimessage/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)


