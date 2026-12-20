---
title: "IGraphClientAsync.FetchTaskAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно получает задачу по её ID."
type: docs
weight: 250
url: /ru/net/aspose.email.clients.graph/igraphclientasync/fetchtaskasync/
---
## IGraphClientAsync.FetchTaskAsync method

Асинхронно получает задачу по её идентификатору.

```csharp
public Task<MapiTask> FetchTaskAsync(string id, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | String | Идентификатор задачи для получения. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит полученный [`MapiTask`](../../../aspose.email.mapi/mapitask/).

### См. также

* class [MapiTask](../../../aspose.email.mapi/mapitask/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


