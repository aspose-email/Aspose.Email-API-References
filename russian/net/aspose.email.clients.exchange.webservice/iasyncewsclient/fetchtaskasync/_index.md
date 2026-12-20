---
title: "IAsyncEwsClient.FetchTaskAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Получает указанную задачу"
type: docs
weight: 280
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchtaskasync/
---
## IAsyncEwsClient.FetchTaskAsync method

Получает указанную задачу.

```csharp
public Task<ExchangeTask> FetchTaskAsync(string taskUri, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| taskUri | String | URI задачи. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Полученный [`ExchangeTask`](../../exchangetask/)

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *taskUri* является `null` или `empty`. |

### См. также

* class [ExchangeTask](../../exchangetask/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


