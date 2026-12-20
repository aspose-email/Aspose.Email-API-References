---
title: "IAsyncPop3Client.DeleteMessageAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncPop3Client. Удаляет сообщение"
type: docs
weight: 20
url: /ru/net/aspose.email.clients.pop3/iasyncpop3client/deletemessageasync/
---
## DeleteMessageAsync(int, IConnection, CancellationToken) {#deletemessageasync}

Удаляет сообщение

```csharp
public Task DeleteMessageAsync(int sequenceNumber, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | Int32 | Подключение к серверу |
| sequenceNumber | IConnection | Последовательный номер сообщения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

## Замечания

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE.

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessageAsync(string, IConnection, CancellationToken) {#deletemessageasync_1}

Удаляет сообщение

```csharp
public Task DeleteMessageAsync(string uniqueId, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | String | Подключение к серверу |
| uniqueId | IConnection | Уникальный идентификатор сообщения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

## Замечания

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE.

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


