---
title: "IAsyncPop3Client.GetMessageHeadersAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncPop3Client. Получает заголовки сообщения"
type: docs
weight: 90
url: /ru/net/aspose.email.clients.pop3/iasyncpop3client/getmessageheadersasync/
---
## GetMessageHeadersAsync(int, IConnection, CancellationToken) {#getmessageheadersasync}

Получает заголовки сообщения

```csharp
public Task<HeaderCollection> GetMessageHeadersAsync(int sequenceNumber, 
    IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | Int32 | Подключение к серверу |
| sequenceNumber | IConnection | Последовательный номер сообщения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Заголовки сообщения

### См. также

* class [HeaderCollection](../../../aspose.email.mime/headercollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)

---

## GetMessageHeadersAsync(string, IConnection, CancellationToken) {#getmessageheadersasync_1}

Получает заголовки сообщения

```csharp
public Task<HeaderCollection> GetMessageHeadersAsync(string uniqueId, 
    IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | String | Подключение к серверу |
| uniqueId | IConnection | Уникальный идентификатор сообщения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Заголовки сообщения

### См. также

* class [HeaderCollection](../../../aspose.email.mime/headercollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


