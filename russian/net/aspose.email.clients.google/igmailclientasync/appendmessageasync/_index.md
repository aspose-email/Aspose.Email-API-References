---
title: "IGmailClientAsync.AppendMessageAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClientAsync. Асинхронно добавляет сообщение к метке INBOX по умолчанию"
type: docs
weight: 10
url: /ru/net/aspose.email.clients.google/igmailclientasync/appendmessageasync/
---
## AppendMessageAsync(MailMessage, CancellationToken) {#appendmessageasync_1}

Асинхронно добавляет сообщение к метке "INBOX" по умолчанию.

```csharp
public Task<string> AppendMessageAsync(MailMessage msg, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | MailMessage | Сообщение для добавления. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит идентификатор сообщения.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(MailMessage, string, CancellationToken) {#appendmessageasync}

Асинхронно добавляет сообщение к указанной метке.

```csharp
public Task<string> AppendMessageAsync(MailMessage msg, string labelName, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | MailMessage | Сообщение для добавления. |
| labelName | String | Имя метки. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит идентификатор сообщения.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


