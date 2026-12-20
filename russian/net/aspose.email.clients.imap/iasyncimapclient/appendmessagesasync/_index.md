---
title: "IAsyncImapClient.AppendMessagesAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "IAsyncImapClient метод. Загружает почтовые сообщения в текущую папку"
type: docs
weight: 30
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/appendmessagesasync/
---
## IAsyncImapClient.AppendMessagesAsync method

Загружает почтовые сообщения в текущую папку

```csharp
public Task<AppendMessagesResult> AppendMessagesAsync(IEnumerable<MailMessage> messages, 
    string folderName = null, IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IEnumerable`1 | Подключение к серверу |
| folderName | String | Папка, которая получит почтовое сообщение |
| сообщения | IConnection | Перечисление электронных сообщений для загрузки |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [AppendMessagesResult](../../appendmessagesresult/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


