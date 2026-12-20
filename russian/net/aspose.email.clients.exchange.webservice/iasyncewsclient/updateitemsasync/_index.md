---
title: "IAsyncEwsClient.UpdateItemsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Обновляет указанные элементы в почтовый ящик"
type: docs
weight: 690
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/updateitemsasync/
---
## IAsyncEwsClient.UpdateItemsAsync method

Обновляет указанные элементы в почтовом ящике.

```csharp
public Task<IEnumerable<ExchangeUploadItemResult>> UpdateItemsAsync(
    IEnumerable<ExchangeStreamedItem> items, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| items | IEnumerable`1 | Элементы, которые нужно обновить. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Массив [`ExchangeUploadItemResult`](../../exchangeuploaditemresult/)

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *items* равно `null` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *items* равно `empty` |

### См. также

* class [ExchangeUploadItemResult](../../exchangeuploaditemresult/)
* class [ExchangeStreamedItem](../../exchangestreameditem/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


