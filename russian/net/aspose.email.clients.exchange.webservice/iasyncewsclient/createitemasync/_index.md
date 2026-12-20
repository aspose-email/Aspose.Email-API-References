---
title: "IAsyncEwsClient.CreateItemAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "IAsyncEwsClient method. Создаёт указанный элемент в указанной папке"
type: docs
weight: 110
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createitemasync/
---
## IAsyncEwsClient.CreateItemAsync method

Создает указанный элемент в указанной папке.

```csharp
public Task<string> CreateItemAsync(MapiMessageItemBase item, string folderUri = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| элемент | MapiMessageItemBase | Элемент для создания. |
| folderUri | String | URI папки, в которой должен быть создан элемент. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

URI элемента

### См. также

* class [MapiMessageItemBase](../../../aspose.email.mapi/mapimessageitembase/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


