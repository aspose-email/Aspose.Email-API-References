---
title: "IGraphClientAsync.FetchCategoryAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно получает категорию Outlook по её идентификатору"
type: docs
weight: 200
url: /ru/net/aspose.email.clients.graph/igraphclientasync/fetchcategoryasync/
---
## IGraphClientAsync.FetchCategoryAsync method

Асинхронно получает категорию Outlook по её идентификатору.

```csharp
public Task<OutlookCategory> FetchCategoryAsync(string itemId, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| itemId | String | Идентификатор категории, которую нужно получить. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит полученную [`OutlookCategory`](../../outlookcategory/).

### См. также

* class [OutlookCategory](../../outlookcategory/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


