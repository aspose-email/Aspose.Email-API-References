---
title: "IGmailClient.AppendMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClient. Непосредственно добавляет сообщение в INBOX, аналогично IMAP APPEND, обходя большинство сканирования и классификации. Не отправляет сообщение."
type: docs
weight: 10
url: /ru/net/aspose.email.clients.google/igmailclient/appendmessage/
---
## AppendMessage(MailMessage) {#appendmessage}

Непосредственно добавляет сообщение в INBOX, аналогично IMAP APPEND, обходя большинство сканирования и классификации. Не отправляет сообщение.

```csharp
public string AppendMessage(MailMessage msg)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | MailMessage | MailMerssage, который будет добавлен. |

### Возвращаемое значение

Идентификатор добавленного сообщения.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IGmailClient](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessage(MailMessage, string) {#appendmessage_1}

Непосредственно добавляет сообщение только в почтовый ящик этого пользователя, аналогично IMAP APPEND, обходя большинство сканирования и классификации. Не отправляет сообщение.

```csharp
public string AppendMessage(MailMessage msg, string labelName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | MailMessage | MailMerssage, который будет добавлен. |
| labelName | String | Имя метки, которая будет применена к добавленному сообщению. Если имя пустое или null, будет применена метка INBOX. |

### Возвращаемое значение

Идентификатор добавленного сообщения.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IGmailClient](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclient/)
* assembly [Aspose.Email](../../../)


