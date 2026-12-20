---
title: "IAsyncEwsClient.CreateItemsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Создаёт указанные элементы в указанной папке"
type: docs
weight: 120
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createitemsasync/
---
## IAsyncEwsClient.CreateItemsAsync method

Создаёт указанные элементы в указанной папке

```csharp
public Task<IEnumerable<ExchangeUploadItemResult>> CreateItemsAsync(
    IEnumerable<ExchangeStreamedItem> items, string parentFolderUri, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| items | IEnumerable`1 | Элементы для загрузки |
| parentFolderUri | String | Указывает папку, в которой размещать элементы |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Массив [`ExchangeUploadItemResult`](../../exchangeuploaditemresult/)

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *items* равно `null` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *items* равно `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *parentFolderUri* равно `null` или `empty` |

### См. также

* class [ExchangeUploadItemResult](../../exchangeuploaditemresult/)
* class [ExchangeStreamedItem](../../exchangestreameditem/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


