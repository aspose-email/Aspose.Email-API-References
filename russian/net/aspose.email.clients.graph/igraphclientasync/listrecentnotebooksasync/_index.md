---
title: "IGraphClientAsync.ListRecentNotebooksAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно перечисляет последние блокноты."
type: docs
weight: 400
url: /ru/net/aspose.email.clients.graph/igraphclientasync/listrecentnotebooksasync/
---
## IGraphClientAsync.ListRecentNotebooksAsync method

Асинхронно перечисляет недавние блокноты.

```csharp
public Task<NotebookCollection> ListRecentNotebooksAsync(bool includePersonalNotebooks, 
    ODataQueryBuilder queryBuilder = null, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| includePersonalNotebooks | Boolean | Определяет, включать ли личные блокноты в результат. |
| queryBuilder | ODataQueryBuilder | Необязательный построитель OData запросов для фильтрации блокнотов. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит коллекцию последних [`Notebook`](../../notebook/).

### См. также

* class [NotebookCollection](../../notebookcollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


