---
title: "IEWSClient.UpdateDelegates"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Обновляет настройки делегированных пользователей, которым предоставлен доступ к указанному почтовому ящику"
type: docs
weight: 1470
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/updatedelegates/
---
## IEWSClient.UpdateDelegates method

Обновляет параметры делегированных пользователей, которым предоставлен доступ к указанному почтовому ящику.

```csharp
public void UpdateDelegates(ExchangeDelegateUserCollection delegateUsers, string mailbox)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| delegateUsers | ExchangeDelegateUserCollection | Коллекция [`ExchangeDelegateUserCollection`](../../exchangedelegateusercollection/), содержащая новые настройки делегатов. |
| почтовый ящик | String | Почтовый ящик, к которому делегированные пользователи имеют доступ. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *delegateUsers* равно `null`. |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* равно `null` или `empty`. |

### См. также

* class [ExchangeDelegateUserCollection](../../exchangedelegateusercollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


