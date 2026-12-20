---
title: "IEWSClient.ListDelegates"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Выводит список пользователей, которым предоставлен доступ к указанному почтовому ящику"
type: docs
weight: 1100
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/listdelegates/
---
## IEWSClient.ListDelegates method

Перечисляет пользователей, которым предоставлен доступ к указанному почтовому ящику.

```csharp
public ExchangeDelegateUserCollection ListDelegates(string mailbox)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| почтовый ящик | String | Почтовый ящик. |

### Возвращаемое значение

Коллекция [`ExchangeDelegateUserCollection`](../../exchangedelegateusercollection/), представляющая делегированных пользователей.

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* равно `null` или `empty`. |

### См. также

* class [ExchangeDelegateUserCollection](../../exchangedelegateusercollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


