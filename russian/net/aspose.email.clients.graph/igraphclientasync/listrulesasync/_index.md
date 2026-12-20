---
title: "IGraphClientAsync.ListRulesAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно перечисляет правила входящих"
type: docs
weight: 410
url: /ru/net/aspose.email.clients.graph/igraphclientasync/listrulesasync/
---
## IGraphClientAsync.ListRulesAsync method

Асинхронно перечисляет правила входящих.

```csharp
public Task<List<InboxRule>> ListRulesAsync(ODataQueryBuilder queryBuilder = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| queryBuilder | ODataQueryBuilder | Необязательный построитель OData‑запросов для фильтрации правил. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит список [`InboxRule`](../../../aspose.email.clients.exchange/inboxrule/).

### См. также

* class [InboxRule](../../../aspose.email.clients.exchange/inboxrule/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


