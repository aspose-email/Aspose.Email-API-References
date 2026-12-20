---
title: "IGraphClientAsync.CreateTaskAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно создаёт задачу в указанном списке задач"
type: docs
weight: 130
url: /ru/net/aspose.email.clients.graph/igraphclientasync/createtaskasync/
---
## IGraphClientAsync.CreateTaskAsync method

Асинхронно создает задачу в указанном списке задач.

```csharp
public Task<MapiTask> CreateTaskAsync(MapiTask task, string taskListUri, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| task | MapiTask | Создать [`MapiTask`](../../../aspose.email.mapi/mapitask/). |
| taskListUri | String | URI списка задач. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит созданный [`MapiTask`](../../../aspose.email.mapi/mapitask/).

### См. также

* class [MapiTask](../../../aspose.email.mapi/mapitask/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


