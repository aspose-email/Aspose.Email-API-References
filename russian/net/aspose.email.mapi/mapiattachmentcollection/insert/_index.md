---
title: "MapiAttachmentCollection.Insert"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiAttachmentCollection. Вставляет вложение в указанную позицию"
type: docs
weight: 40
url: /ru/net/aspose.email.mapi/mapiattachmentcollection/insert/
---
## Insert(int, MapiAttachment) {#insert}

Вставляет вложение в указанную позицию.

```csharp
public void Insert(int index, MapiAttachment item)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| индекс | Int32 | Нулевая позиция, в которую вставлять. |
| элемент | MapiAttachment | Вложение для вставки. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | *index* меньше нуля или больше количества вложений. |

### См. также

* class [MapiAttachment](../../mapiattachment/)
* class [MapiAttachmentCollection](../)
* namespace [Aspose.Email.Mapi](../../mapiattachmentcollection/)
* assembly [Aspose.Email](../../../)

---

## Insert(int, string, MapiMessage) {#insert_2}

Вставляет сообщение как вложенное вложение в указанную позицию.

```csharp
public void Insert(int index, string name, MapiMessage msg)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| индекс | Int32 | Нулевая позиция, в которую вставлять. |
| name | String | Имя вложения. |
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


