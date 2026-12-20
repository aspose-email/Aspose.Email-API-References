---
title: "IGraphClientAsync.ListCategoriesAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно перечисляет категории Outlook"
type: docs
weight: 330
url: /ru/net/aspose.email.clients.graph/igraphclientasync/listcategoriesasync/
---
## IGraphClientAsync.ListCategoriesAsync method

Асинхронно перечисляет категории Outlook.

```csharp
public Task<List<OutlookCategory>> ListCategoriesAsync(ODataQueryBuilder queryBuilder = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| queryBuilder | ODataQueryBuilder | Необязательный построитель OData-запросов для фильтрации категорий. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит список [`OutlookCategory`](../../outlookcategory/).

### См. также

* class [OutlookCategory](../../outlookcategory/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


