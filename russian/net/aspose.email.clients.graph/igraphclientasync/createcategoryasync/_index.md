---
title: "IGraphClientAsync.CreateCategoryAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно создаёт новую категорию Outlook."
type: docs
weight: 60
url: /ru/net/aspose.email.clients.graph/igraphclientasync/createcategoryasync/
---
## IGraphClientAsync.CreateCategoryAsync method

Асинхронно создает новую категорию Outlook.

```csharp
public Task<OutlookCategory> CreateCategoryAsync(string displayName, CategoryPreset preset, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| displayName | String | Отображаемое имя категории. |
| предустановка | CategoryPreset | Предустановка категории. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит созданную [`OutlookCategory`](../../outlookcategory/).

### См. также

* class [OutlookCategory](../../outlookcategory/)
* enum [CategoryPreset](../../categorypreset/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


