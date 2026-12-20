---
title: "IGraphClientAsync.ListContactsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно перечисляет MapiContact из родительской папки"
type: docs
weight: 350
url: /ru/net/aspose.email.clients.graph/igraphclientasync/listcontactsasync/
---
## IGraphClientAsync.ListContactsAsync method

Асинхронно перечисляет MapiContact из родительской папки.

```csharp
public Task<MapiContactCollection> ListContactsAsync(string id, 
    ODataQueryBuilder queryBuilder = null, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | String | Идентификатор родительской папки. |
| queryBuilder | ODataQueryBuilder | Необязательный построитель OData‑запросов для фильтрации контактов. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит список MapiContact папки.

### См. также

* class [MapiContactCollection](../../../aspose.email.mapi/mapicontactcollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


