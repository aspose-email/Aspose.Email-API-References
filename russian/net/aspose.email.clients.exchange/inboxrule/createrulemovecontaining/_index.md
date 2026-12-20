---
title: "InboxRule.CreateRuleMoveContaining"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод InboxRule. Создаёт правило входящих, которое перемещает сообщения, содержащие указанные строки в теле или теме, в указанную папку"
type: docs
weight: 40
url: /ru/net/aspose.email.clients.exchange/inboxrule/createrulemovecontaining/
---
## InboxRule.CreateRuleMoveContaining method

Создаёт правило входящей почты, которое перемещает сообщения, содержащие указанные строки в теле или в теме, в указанный каталог.

```csharp
public static InboxRule CreateRuleMoveContaining(string[] filter, string destinationFolderId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| фильтр | String[] | Строки для поиска |
| destinationFolderId | String | Идентификатор папки, в которую будут перемещаться сообщения |

### Возвращаемое значение

Созданный [`InboxRule`](../)

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *filter* равно `null` или `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *destinationFolderId* является `null` или `empty` |

### См. также

* class [InboxRule](../)
* namespace [Aspose.Email.Clients.Exchange](../../inboxrule/)
* assembly [Aspose.Email](../../../)


