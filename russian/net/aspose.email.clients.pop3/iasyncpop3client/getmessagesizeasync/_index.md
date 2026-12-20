---
title: "IAsyncPop3Client.GetMessageSizeAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncPop3Client. Получает размер сообщения"
type: docs
weight: 110
url: /ru/net/aspose.email.clients.pop3/iasyncpop3client/getmessagesizeasync/
---
## GetMessageSizeAsync(string, IConnection, CancellationToken) {#getmessagesizeasync_1}

Получает размер сообщения

```csharp
public Task<long> GetMessageSizeAsync(string uniqueId, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | String | Подключение к серверу |
| uniqueId | IConnection | Уникальный идентификатор сообщения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Размер сообщения

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)

---

## GetMessageSizeAsync(int, IConnection, CancellationToken) {#getmessagesizeasync}

Получает размер сообщения

```csharp
public Task<long> GetMessageSizeAsync(int sequenceNumber, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | Int32 | Подключение к серверу |
| sequenceNumber | IConnection | Последовательный номер сообщения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Размер сообщения

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


