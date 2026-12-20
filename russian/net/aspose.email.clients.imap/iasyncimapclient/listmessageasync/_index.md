---
title: "IAsyncImapClient.ListMessageAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncImapClient. Получает информацию о сообщении"
type: docs
weight: 230
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/listmessageasync/
---
## ListMessageAsync(int, IEnumerable&lt;string&gt;, IConnection, CancellationToken) {#listmessageasync}

Получает информацию о сообщении.

```csharp
public Task<ImapMessageInfo> ListMessageAsync(int sequenceNumber, 
    IEnumerable<string> messageExtraFields = null, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | Int32 | Подключение к серверу |
| sequenceNumber | IEnumerable`1 | Последовательный номер сообщения |
| messageExtraFields | IConnection | Список дополнительных параметров сообщения, которые будут запрошены. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageInfo](../../imapmessageinfo/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessageAsync(string, IEnumerable&lt;string&gt;, IConnection, CancellationToken) {#listmessageasync_1}

Получает информацию о сообщении.

```csharp
public Task<ImapMessageInfo> ListMessageAsync(string uniqueId, 
    IEnumerable<string> messageExtraFields = null, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | String | Подключение к серверу |
| uniqueId | IEnumerable`1 | Уникальный идентификатор сообщения. |
| messageExtraFields | IConnection | Список дополнительных параметров сообщения, которые будут запрошены. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageInfo](../../imapmessageinfo/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


