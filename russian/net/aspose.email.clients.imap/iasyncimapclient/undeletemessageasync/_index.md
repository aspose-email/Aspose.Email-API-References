---
title: "IAsyncImapClient.UndeleteMessageAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncImapClient. Помечает сообщение с указанным номером последовательности как не удалённое"
type: docs
weight: 400
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/undeletemessageasync/
---
## UndeleteMessageAsync(int, long, IConnection, CancellationToken) {#undeletemessageasync}

Помечает сообщение с указанным порядковым номером как не удалённое

```csharp
public Task UndeleteMessageAsync(int sequenceNumber, long modificationSequence = 0, 
    IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | Int32 | Подключение к серверу |
| sequenceNumber | Int64 | Последовательный номер сообщения |
| modificationSequence | IConnection | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)

---

## UndeleteMessageAsync(string, long, IConnection, CancellationToken) {#undeletemessageasync_1}

Помечает сообщение с указанным порядковым номером как не удалённое.

```csharp
public Task UndeleteMessageAsync(string uniqueId, long modificationSequence = 0, 
    IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | String | Подключение к серверу |
| uniqueId | Int64 | Уникальный идентификатор сообщения. |
| modificationSequence | IConnection | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


