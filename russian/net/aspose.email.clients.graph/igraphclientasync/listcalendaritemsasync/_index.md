---
title: "IGraphClientAsync.ListCalendarItemsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно перечисляет элементы MapiCalendar из календаря"
type: docs
weight: 310
url: /ru/net/aspose.email.clients.graph/igraphclientasync/listcalendaritemsasync/
---
## IGraphClientAsync.ListCalendarItemsAsync method

Асинхронно перечисляет элементы MapiCalendar из календаря.

```csharp
public Task<MapiCalendarCollection> ListCalendarItemsAsync(string id, 
    ODataQueryBuilder queryBuilder = null, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | String | Идентификатор календаря. |
| queryBuilder | ODataQueryBuilder | Необязательный построитель OData‑запросов для фильтрации календарей. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит список MapiCalendar календаря.

### См. также

* class [MapiCalendarCollection](../../../aspose.email.mapi/mapicalendarcollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


