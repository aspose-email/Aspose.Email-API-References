---
title: "IGraphClientAsync.ListNotebooksAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно перечисляет блокноты"
type: docs
weight: 380
url: /ru/net/aspose.email.clients.graph/igraphclientasync/listnotebooksasync/
---
## IGraphClientAsync.ListNotebooksAsync method

Асинхронно перечисляет блокноты.

```csharp
public Task<NotebookCollection> ListNotebooksAsync(ODataQueryBuilder queryBuilder = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| queryBuilder | ODataQueryBuilder | Необязательный построитель OData запросов для фильтрации блокнотов. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит коллекцию [`Notebook`](../../notebook/).

### См. также

* class [NotebookCollection](../../notebookcollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


