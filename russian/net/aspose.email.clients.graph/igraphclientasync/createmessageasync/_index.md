---
title: "IGraphClientAsync.CreateMessageAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно создаёт сообщение в указанной папке."
type: docs
weight: 90
url: /ru/net/aspose.email.clients.graph/igraphclientasync/createmessageasync/
---
## CreateMessageAsync(string, MapiMessage, CancellationToken) {#createmessageasync_1}

Асинхронно создает сообщение в указанной папке.

```csharp
public Task<MapiMessage> CreateMessageAsync(string folderId, MapiMessage message, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderId | String | Идентификатор папки, в которой будет создано сообщение. |
| message | MapiMessage | Объект [`MapiMessage`](../../../aspose.email.mapi/mapimessage/) для создания. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит созданный [`MapiMessage`](../../../aspose.email.mapi/mapimessage/).

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)

---

## CreateMessageAsync(string, MailMessage, CancellationToken) {#createmessageasync}

Асинхронно создает почтовое сообщение в указанной папке.

```csharp
public Task<MailMessage> CreateMessageAsync(string folderId, MailMessage message, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderId | String | Идентификатор папки, в которой будет создано почтовое сообщение. |
| message | MailMessage | Объект [`MailMessage`](../../../aspose.email/mailmessage/) для создания. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит созданный [`MailMessage`](../../../aspose.email/mailmessage/).

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


