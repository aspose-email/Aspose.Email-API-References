---
title: "IAsyncEwsClient.ExportItemsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Экспортирует указанные элементы из почтового ящика"
type: docs
weight: 210
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/exportitemsasync/
---
## IAsyncEwsClient.ExportItemsAsync method

Экспортирует указанные элементы из почтового ящика

```csharp
public Task<IEnumerable<ExchangeStreamedItem>> ExportItemsAsync(IEnumerable<string> itemIds, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| itemIds | IEnumerable`1 | Идентификаторы элементов для экспорта |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Массив [`ExchangeStreamedItem`](../../exchangestreameditem/)

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *itemIds* равно `null` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *itemIds* равно `empty` |

### См. также

* class [ExchangeStreamedItem](../../exchangestreameditem/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


