---
title: "IAsyncImapClient.CopyMessageAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "IAsyncImapClient метод. Копирует сообщение"
type: docs
weight: 80
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/copymessageasync/
---
## CopyMessageAsync(int, string, IConnection, CancellationToken) {#copymessageasync}

Копирует сообщение

```csharp
public Task<string> CopyMessageAsync(int sequenceNumber, string folderName, 
    IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | Int32 | Подключение к серверу |
| sequenceNumber | String | Последовательный номер сообщения |
| folderName | IConnection | Имя папки, в которую будет скопировано сообщение |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Если сервер поддерживает расширение UIDPLUS, возвращает уникальный идентификатор скопированного сообщения, иначе возвращает null. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)

---

## CopyMessageAsync(string, string, IConnection, CancellationToken) {#copymessageasync_1}

Копирует сообщение.

```csharp
public Task<string> CopyMessageAsync(string uniqueId, string folderName, 
    IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | String | Подключение к серверу. |
| uniqueId | String | UID сообщения. |
| folderName | IConnection | Имя папки, в которую должно быть скопировано сообщение. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Если сервер поддерживает расширение UIDPLUS, возвращает уникальный идентификатор скопированного сообщения, в противном случае возвращает null. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


