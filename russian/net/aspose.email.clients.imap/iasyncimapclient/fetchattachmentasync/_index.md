---
title: "IAsyncImapClient.FetchAttachmentAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncImapClient. Получает указанное вложение."
type: docs
weight: 140
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/fetchattachmentasync/
---
## IAsyncImapClient.FetchAttachmentAsync method

Получает указанный вложенный файл.

```csharp
public Task<Attachment> FetchAttachmentAsync(int sequenceNumber, string attachmentName, 
    IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | Int32 | Подключение к серверу. |
| sequenceNumber | String | Последовательный номер сообщения. |
| attachmentName | IConnection | Имя вложения. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

[`Attachment`](../../../aspose.email/attachment/) that represents the attachment.

### См. также

* class [Attachment](../../../aspose.email/attachment/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


