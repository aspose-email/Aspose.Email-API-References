---
title: "IAsyncPop3Client.FetchMessageAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncPop3Client. Получает сообщение"
type: docs
weight: 40
url: /ru/net/aspose.email.clients.pop3/iasyncpop3client/fetchmessageasync/
---
## FetchMessageAsync(string, IConnection, CancellationToken) {#fetchmessageasync_1}

Получает сообщение

```csharp
public Task<MailMessage> FetchMessageAsync(string uniqueId, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | String | Подключение к серверу |
| uniqueId | IConnection | Уникальный идентификатор сообщения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Сообщение

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)

---

## FetchMessageAsync(int, IConnection, CancellationToken) {#fetchmessageasync}

Получает сообщение

```csharp
public Task<MailMessage> FetchMessageAsync(int sequenceNumber, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | Int32 | Подключение к серверу |
| sequenceNumber | IConnection | Последовательный номер сообщения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Сообщение

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


