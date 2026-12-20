---
title: "IGraphClientAsync.ListCalendarsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно перечисляет элементы CalendarInfo."
type: docs
weight: 320
url: /ru/net/aspose.email.clients.graph/igraphclientasync/listcalendarsasync/
---
## IGraphClientAsync.ListCalendarsAsync method

Асинхронно перечисляет элементы CalendarInfo.

```csharp
public Task<CalendarInfoCollection> ListCalendarsAsync(ODataQueryBuilder queryBuilder = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| queryBuilder | ODataQueryBuilder | Необязательный построитель OData‑запросов для фильтрации календарей. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит список CalendarInfo.

### См. также

* class [CalendarInfoCollection](../../calendarinfocollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


