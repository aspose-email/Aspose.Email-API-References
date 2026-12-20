---
title: "IAsyncImapClient.UnselectFolderAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncImapClient. Снимает выделение с текущей выбранной папки. Если свойство doNotExpunge равно true, все помеченные как удалённые сообщения удаляются, иначе удаление отменяется. Обратите внимание, что эта операция работает только если сервер поддерживает RFC3691. Подробнее https//tools.ietf.org/html/rfc3691"
type: docs
weight: 410
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/unselectfolderasync/
---
## IAsyncImapClient.UnselectFolderAsync method

Снимает выделение с папок, которые в данный момент выбраны. Если свойство doNotExpunge установлено в true, все сообщения, помеченные как удалённые, удаляются, иначе удаление отменяется. Обратите внимание, эта операция работает только в случае, если сервер поддерживает RFC3691. Подробнее https://tools.ietf.org/html/rfc3691

```csharp
public Task UnselectFolderAsync(bool doNotExpunge = false, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | Boolean | Подключение к серверу |
| doNotExpunge | IConnection | Указывает, следует ли удалять сообщения, помеченные как удалённые. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


