---
title: "IGraphClientAsync.SendAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно отправляет черновик сообщения по его ID."
type: docs
weight: 470
url: /ru/net/aspose.email.clients.graph/igraphclientasync/sendasync/
---
## SendAsync(string, CancellationToken) {#sendasync_3}

Асинхронно отправляет черновик сообщения по его идентификатору.

```csharp
public Task SendAsync(string itemId, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| itemId | String | Идентификатор черновика сообщения для отправки. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию отправки.

### См. также

* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(MapiMessage, CancellationToken) {#sendasync_2}

Асинхронно отправляет [`MapiMessage`](../../../aspose.email.mapi/mapimessage/).

```csharp
public Task SendAsync(MapiMessage message, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MapiMessage | [`MapiMessage`](../../../aspose.email.mapi/mapimessage/) для отправки. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию отправки.

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(MapiMessage, bool, CancellationToken) {#sendasync_1}

Асинхронно отправляет [`MapiMessage`](../../../aspose.email.mapi/mapimessage/) с опцией сохранить в Sent Items.

```csharp
public Task SendAsync(MapiMessage message, bool saveToSentItems, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MapiMessage | [`MapiMessage`](../../../aspose.email.mapi/mapimessage/) для отправки. |
| saveToSentItems | Boolean | Определяет, сохранять ли сообщение в Sent Items. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию отправки.

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(MailMessage, CancellationToken) {#sendasync}

Асинхронно отправляет [`MailMessage`](../../../aspose.email/mailmessage/).

```csharp
public Task SendAsync(MailMessage message, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MailMessage | [`MailMessage`](../../../aspose.email/mailmessage/) для отправки. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию отправки.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


