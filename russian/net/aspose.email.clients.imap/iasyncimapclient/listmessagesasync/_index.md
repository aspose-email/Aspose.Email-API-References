---
title: "IAsyncImapClient.ListMessagesAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncImapClient. Получает список сообщений в указанной папке"
type: docs
weight: 240
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/listmessagesasync/
---
## ListMessagesAsync(string, long, bool, IEnumerable&lt;string&gt;, IConnection, CancellationToken) {#listmessagesasync_1}

Получает список сообщений в указанной папке

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(string folderName = null, 
    long modificationSequence = 0, bool retrieveRecursively = false, 
    IEnumerable<string> messageExtraFields = null, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | String | Подключение к серверу |
| folderName | Int64 | Папка для получения сообщений. |
| modificationSequence | Boolean | Последовательность модификаций |
| retrieveRecursively | IEnumerable`1 | Указывает, нужно ли получать сообщения рекурсивно. |
| messageExtraFields | IConnection | Список дополнительных параметров сообщения, которые будут запрошены. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(MailQuery, string, int, IConnection, CancellationToken) {#listmessagesasync}

Получает список сообщений в текущей папке.

```csharp
public Task<ImapMessageInfoCollection> ListMessagesAsync(MailQuery query, string folderName = null, 
    int maxNumberOfMessages = 0, IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | MailQuery | Подключение к серверу |
| folderName | String | Расположение сообщений |
| query | Int32 | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) которая представляет запрос поиска. |
| maxNumberOfMessages | IConnection | Максимальное количество сообщений. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Коллекция объектов ImapMessageInfo.

### См. также

* class [ImapMessageInfoCollection](../../imapmessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


