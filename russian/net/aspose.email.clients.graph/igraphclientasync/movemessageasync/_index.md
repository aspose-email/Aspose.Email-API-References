---
title: "IGraphClientAsync.MoveMessageAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно перемещает сообщение в новую родительскую папку"
type: docs
weight: 450
url: /ru/net/aspose.email.clients.graph/igraphclientasync/movemessageasync/
---
## IGraphClientAsync.MoveMessageAsync method

Асинхронно перемещает сообщение в новую родительскую папку.

```csharp
public Task<MapiMessage> MoveMessageAsync(string newParentId, string itemId, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| newParentId | String | Идентификатор новой родительской папки. |
| itemId | String | Идентификатор сообщения, которое нужно переместить. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит перемещённый [`MapiMessage`](../../../aspose.email.mapi/mapimessage/).

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


