---
title: "IAsyncEwsClient.SetReadFlagAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Помечает указанное сообщение как прочитанное"
type: docs
weight: 630
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/setreadflagasync/
---
## IAsyncEwsClient.SetReadFlagAsync method

Помечает указанное сообщение как прочитанное.

```csharp
public Task SetReadFlagAsync(string messageUri, bool isRead = true, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | String | URI сообщения. |
| isRead | Boolean | Значение, указывающее, было ли сообщение прочитано. |
| cancellationToken | CancellationToken | Токен отмены. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* равно `null` или `empty`. |

### См. также

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


