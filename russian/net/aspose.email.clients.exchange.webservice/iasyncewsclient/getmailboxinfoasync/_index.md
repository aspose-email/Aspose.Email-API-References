---
title: "IAsyncEwsClient.GetMailboxInfoAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Получает информацию о почтовом ящике"
type: docs
weight: 370
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getmailboxinfoasync/
---
## IAsyncEwsClient.GetMailboxInfoAsync method

Получает информацию о почтовом ящике

```csharp
public Task<ExchangeMailboxInfo> GetMailboxInfoAsync(string mailbox = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| почтовый ящик | String | Почтовый ящик для чтения. Примечание: если почтовый ящик установлен в `null` или `empty`, будет использован почтовый ящик по умолчанию |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

[`ExchangeMailboxInfo`](../../../aspose.email.clients.exchange/exchangemailboxinfo/) that represents mailbox information

### Исключения

| исключение | условие |
| --- | --- |
| [ExchangeException](../../../aspose.email/exchangeexception/) | Информацию о почтовом ящике нельзя прочитать. |

### См. также

* class [ExchangeMailboxInfo](../../../aspose.email.clients.exchange/exchangemailboxinfo/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


