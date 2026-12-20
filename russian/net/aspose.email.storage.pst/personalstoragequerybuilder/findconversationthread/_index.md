---
title: "PersonalStorageQueryBuilder.FindConversationThread"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorageQueryBuilder. Добавляет условие, которое находит сообщения той же беседы, что и указанное сообщение"
type: docs
weight: 110
url: /ru/net/aspose.email.storage.pst/personalstoragequerybuilder/findconversationthread/
---
## PersonalStorageQueryBuilder.FindConversationThread method

Добавляет условие, находящее сообщения той же беседы, что и указанное сообщение.

```csharp
public MailQuery FindConversationThread(MessageInfo relatedMessage)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| relatedMessage | MessageInfo | Сообщение беседы. |

### Возвращаемое значение

Запрос для беседы, или `null`, если *relatedMessage* не имеет индекса беседы или темы.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *relatedMessage* равен `null`. |

### См. также

* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [MessageInfo](../../messageinfo/)
* class [PersonalStorageQueryBuilder](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstoragequerybuilder/)
* assembly [Aspose.Email](../../../)


