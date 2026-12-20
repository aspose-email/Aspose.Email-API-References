---
title: "IEWSClient.UpdateDelegate"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Обновляет настройки делегата, которому предоставлен доступ к указанному почтовому ящику"
type: docs
weight: 1460
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/updatedelegate/
---
## IEWSClient.UpdateDelegate method

Обновляет параметры делегированного пользователя, которому предоставлен доступ к указанному почтовому ящику.

```csharp
public void UpdateDelegate(ExchangeDelegateUser delegateUser, string mailbox)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| delegateUser | ExchangeDelegateUser | Новые настройки делегата. |
| почтовый ящик | String | Почтовый ящик, к которому делегату предоставлен доступ. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *delegateUser* равно `null`. |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *mailbox* равно `null` или `empty`. |

### См. также

* class [ExchangeDelegateUser](../../exchangedelegateuser/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


