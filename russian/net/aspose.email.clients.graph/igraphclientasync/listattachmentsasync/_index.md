---
title: "IGraphClientAsync.ListAttachmentsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно перечисляет вложения для указанного элемента"
type: docs
weight: 300
url: /ru/net/aspose.email.clients.graph/igraphclientasync/listattachmentsasync/
---
## IGraphClientAsync.ListAttachmentsAsync method

Асинхронно перечисляет вложения для указанного элемента.

```csharp
public Task<MapiAttachmentCollection> ListAttachmentsAsync(string id, 
    ODataQueryBuilder queryBuilder = null, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | String | Идентификатор родительского элемента (сообщение, событие и т.д.). |
| queryBuilder | ODataQueryBuilder | Необязательный построитель OData‑запросов для фильтрации вложений. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит коллекцию [`MapiAttachment`](../../../aspose.email.mapi/mapiattachment/).

### См. также

* class [MapiAttachmentCollection](../../../aspose.email.mapi/mapiattachmentcollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


