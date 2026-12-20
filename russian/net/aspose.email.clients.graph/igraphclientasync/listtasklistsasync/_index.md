---
title: "IGraphClientAsync.ListTaskListsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно перечисляет списки задач"
type: docs
weight: 420
url: /ru/net/aspose.email.clients.graph/igraphclientasync/listtasklistsasync/
---
## IGraphClientAsync.ListTaskListsAsync method

Асинхронно перечисляет списки задач.

```csharp
public Task<TaskListInfoCollection> ListTaskListsAsync(ODataQueryBuilder queryBuilder = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| queryBuilder | ODataQueryBuilder | Необязательный конструктор OData‑запросов для фильтрации списков задач. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит коллекцию [`TaskListInfo`](../../tasklistinfo/).

### См. также

* class [TaskListInfoCollection](../../tasklistinfocollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


