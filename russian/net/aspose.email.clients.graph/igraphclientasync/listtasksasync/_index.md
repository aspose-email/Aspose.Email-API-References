---
title: "IGraphClientAsync.ListTasksAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно перечисляет задачи в указанном списке задач"
type: docs
weight: 430
url: /ru/net/aspose.email.clients.graph/igraphclientasync/listtasksasync/
---
## IGraphClientAsync.ListTasksAsync method

Асинхронно перечисляет задачи в указанном списке задач.

```csharp
public Task<MapiTaskCollection> ListTasksAsync(string id, ODataQueryBuilder queryBuilder = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | String | Идентификатор списка задач. |
| queryBuilder | ODataQueryBuilder | Необязательный построитель OData‑запросов для фильтрации задач. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит коллекцию [`MapiTask`](../../../aspose.email.mapi/mapitask/).

### См. также

* class [MapiTaskCollection](../../../aspose.email.mapi/mapitaskcollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


