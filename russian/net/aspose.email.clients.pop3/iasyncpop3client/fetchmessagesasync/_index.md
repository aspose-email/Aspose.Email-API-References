---
title: "IAsyncPop3Client.FetchMessagesAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncPop3Client. Асинхронно получает сообщения"
type: docs
weight: 50
url: /ru/net/aspose.email.clients.pop3/iasyncpop3client/fetchmessagesasync/
---
## FetchMessagesAsync(IEnumerable&lt;int&gt;, IConnection, CancellationToken) {#fetchmessagesasync}

Асинхронно получает сообщения

```csharp
public Task<IEnumerable<MailMessage>> FetchMessagesAsync(IEnumerable<int> sequenceNumbers, 
    IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IEnumerable`1 | Подключение к серверу |
| sequenceNumbers | IConnection | Последовательные номера сообщений |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Сообщения

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)

---

## FetchMessagesAsync(IEnumerable&lt;string&gt;, IConnection, CancellationToken) {#fetchmessagesasync_1}

Асинхронно получает сообщения

```csharp
public Task<IEnumerable<MailMessage>> FetchMessagesAsync(IEnumerable<string> uIds, 
    IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IEnumerable`1 | Подключение к серверу |
| uIds | IConnection | Последовательные номера сообщений |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Сообщения

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


