---
title: "IAsyncImapClient.AppendMessageAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncImapClient. Загружает почтовое сообщение в указанную папку"
type: docs
weight: 20
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/appendmessageasync/
---
## IAsyncImapClient.AppendMessageAsync method

Загружает почтовое сообщение в указанную папку

```csharp
public Task<string> AppendMessageAsync(MailMessage message, string folderName = null, 
    IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | MailMessage | Подключение к серверу |
| folderName | String | Папка, которая получит почтовое сообщение |
| message | IConnection | Почтовое сообщение для загрузки |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


