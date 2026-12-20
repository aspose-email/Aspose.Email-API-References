---
title: "IAsyncEwsClient.MarkAllItemsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Помечает все элементы в указанных папках"
type: docs
weight: 540
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/markallitemsasync/
---
## IAsyncEwsClient.MarkAllItemsAsync method

Помечает все элементы в указанных папках.

```csharp
public Task MarkAllItemsAsync(IEnumerable<string> folderIds = null, bool read = true, 
    bool suppressReadReceipts = true, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| read | IEnumerable`1 | Устанавливает состояние прочитано/непрочитано для сообщений в указанной папке. True — пометить сообщения в папке как прочитанные. False — пометить сообщения как непрочитанные. |
| suppressReadReceipts | Boolean | True — подавлять отправку уведомлений о прочтении сообщений; иначе false. |
| folderIds | Boolean | Список URI папок для обработки. По умолчанию установлен URI входящих. |
| cancellationToken | CancellationToken | Токен отмены. |

### См. также

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


