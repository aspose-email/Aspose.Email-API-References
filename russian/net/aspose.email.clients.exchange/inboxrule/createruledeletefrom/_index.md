---
title: "InboxRule.CreateRuleDeleteFrom"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод InboxRule. Создает правило входящих, которое удаляет сообщения от указанных отправителей"
type: docs
weight: 30
url: /ru/net/aspose.email.clients.exchange/inboxrule/createruledeletefrom/
---
## InboxRule.CreateRuleDeleteFrom method

Создаёт правило входящей почты, которое удаляет сообщения от указанных отправителей.

```csharp
public static InboxRule CreateRuleDeleteFrom(MailAddress from)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| from | MailAddress | [`EmailAddress`](../../../aspose.email.personalinfo/emailaddress/) отправителя |

### Возвращаемое значение

Созданный [`InboxRule`](../)

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *from* равно `null` |

### См. также

* class [MailAddress](../../../aspose.email/mailaddress/)
* class [InboxRule](../)
* namespace [Aspose.Email.Clients.Exchange](../../inboxrule/)
* assembly [Aspose.Email](../../../)


