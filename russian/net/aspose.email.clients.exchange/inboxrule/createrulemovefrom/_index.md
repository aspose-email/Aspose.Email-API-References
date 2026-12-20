---
title: "InboxRule.CreateRuleMoveFrom"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод InboxRule. Создает правило входящей почты, которое перемещает сообщения от указанных отправителей в указанную папку"
type: docs
weight: 50
url: /ru/net/aspose.email.clients.exchange/inboxrule/createrulemovefrom/
---
## InboxRule.CreateRuleMoveFrom method

Создаёт правило входящей почты, которое перемещает сообщения от указанных отправителей в указанный каталог.

```csharp
public static InboxRule CreateRuleMoveFrom(MailAddress from, string destinationFolderId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| from | MailAddress | [`EmailAddress`](../../../aspose.email.personalinfo/emailaddress/) отправителя |
| destinationFolderId | String | Идентификатор папки, в которую будут перемещаться сообщения |

### Возвращаемое значение

Созданный [`InboxRule`](../)

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *from* равно `null` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *destinationFolderId* является `null` или `empty` |

### См. также

* class [MailAddress](../../../aspose.email/mailaddress/)
* class [InboxRule](../)
* namespace [Aspose.Email.Clients.Exchange](../../inboxrule/)
* assembly [Aspose.Email](../../../)


