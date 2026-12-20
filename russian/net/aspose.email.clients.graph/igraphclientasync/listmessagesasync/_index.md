---
title: "IGraphClientAsync.ListMessagesAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно перечисляет MessageInfo из родительской папки."
type: docs
weight: 370
url: /ru/net/aspose.email.clients.graph/igraphclientasync/listmessagesasync/
---
## ListMessagesAsync(string, ODataQueryBuilder, CancellationToken) {#listmessagesasync_1}

Асинхронно перечисляет MessageInfo из родительской папки.

```csharp
public Task<MessageInfoCollection> ListMessagesAsync(string id, 
    ODataQueryBuilder queryBuilder = null, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | String | Идентификатор родительской папки. |
| queryBuilder | ODataQueryBuilder | Необязательный конструктор OData‑запросов для фильтрации сообщений. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит список MessageInfo папки.

### См. также

* class [MessageInfoCollection](../../messageinfocollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(string, PageInfo, MailQuery, CancellationToken) {#listmessagesasync}

Асинхронно перечисляет MessageInfo из родительской папки с постраничным выводом и запросом.

```csharp
public Task<GraphMessagePageInfo> ListMessagesAsync(string id, PageInfo page, MailQuery query, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | String | Идентификатор родительской папки. |
| страница | PageInfo | Информация о странице. |
| запрос | MailQuery | MailQuery, представляющий запрос поиска. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит список MessageInfo папки.

### См. также

* class [GraphMessagePageInfo](../../graphmessagepageinfo/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


