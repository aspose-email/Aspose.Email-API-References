---
title: "IGraphClientAsync.CopyMessageAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно копирует сообщение в новую родительскую папку"
type: docs
weight: 20
url: /ru/net/aspose.email.clients.graph/igraphclientasync/copymessageasync/
---
## IGraphClientAsync.CopyMessageAsync method

Асинхронно копирует сообщение в новую родительскую папку.

```csharp
public Task<MapiMessage> CopyMessageAsync(string newParentId, string itemId, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| newParentId | String | Идентификатор новой родительской папки. |
| itemId | String | Идентификатор сообщения для копирования. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит скопированное [`MapiMessage`](../../../aspose.email.mapi/mapimessage/).

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


