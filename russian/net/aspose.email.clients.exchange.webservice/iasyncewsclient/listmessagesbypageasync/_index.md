---
title: "IAsyncEwsClient.ListMessagesByPageAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Перечисляет сообщения в указанной папке"
type: docs
weight: 460
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listmessagesbypageasync/
---
## ListMessagesByPageAsync(string, int, int, MailQuery, CancellationToken) {#listmessagesbypageasync_1}

Перечислить сообщения в указанной папке.

```csharp
public Task<ExchangeMessagePageInfo> ListMessagesByPageAsync(string folder, int itemsPerPage, 
    int offset = 0, MailQuery query = null, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | Папка для поиска сообщений. |
| itemsPerPage | Int32 | Количество элементов на странице. |
| offset | Int32 | Смещение следующей страницы в представлении |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) представляет критерии поиска. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### См. также

* class [ExchangeMessagePageInfo](../../../aspose.email.clients.exchange/exchangemessagepageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPageAsync(string, PageInfo, CancellationToken) {#listmessagesbypageasync}

Перечислить сообщения в указанной папке.

```csharp
public Task<ExchangeMessagePageInfo> ListMessagesByPageAsync(string folder, PageInfo pageInfo, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | Папка для поиска сообщений. |
| pageInfo | PageInfo | Информация о странице |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### См. также

* class [ExchangeMessagePageInfo](../../../aspose.email.clients.exchange/exchangemessagepageinfo/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


