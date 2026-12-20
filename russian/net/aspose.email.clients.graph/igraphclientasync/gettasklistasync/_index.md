---
title: "IGraphClientAsync.GetTaskListAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно получает список задач по его идентификатору"
type: docs
weight: 290
url: /ru/net/aspose.email.clients.graph/igraphclientasync/gettasklistasync/
---
## IGraphClientAsync.GetTaskListAsync method

Асинхронно получает список задач по его идентификатору.

```csharp
public Task<TaskListInfo> GetTaskListAsync(string id, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | String | Идентификатор списка задач для получения. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит полученный [`TaskListInfo`](../../tasklistinfo/).

### См. также

* class [TaskListInfo](../../tasklistinfo/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


