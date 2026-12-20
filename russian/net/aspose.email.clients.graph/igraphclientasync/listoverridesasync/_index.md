---
title: "IGraphClientAsync.ListOverridesAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно перечисляет переопределения классификации."
type: docs
weight: 390
url: /ru/net/aspose.email.clients.graph/igraphclientasync/listoverridesasync/
---
## IGraphClientAsync.ListOverridesAsync method

Асинхронно перечисляет переопределения классификации.

```csharp
public Task<List<ClassificationOverride>> ListOverridesAsync(ODataQueryBuilder queryBuilder = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| queryBuilder | ODataQueryBuilder | Необязательный конструктор OData‑запросов для фильтрации переопределений. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит список [`ClassificationOverride`](../../classificationoverride/).

### См. также

* class [ClassificationOverride](../../classificationoverride/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


