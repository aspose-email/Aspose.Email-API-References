---
title: "ImapClient.FetchAttachmentAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ImapClient. Получает указанное вложение"
type: docs
weight: 650
url: /ru/net/aspose.email.clients.imap/imapclient/fetchattachmentasync/
---
## FetchAttachmentAsync(IConnection, int, string) {#fetchattachmentasync}

Получает указанное вложение

```csharp
public Task<Attachment> FetchAttachmentAsync(IConnection connection, int sequenceNumber, 
    string attachmentName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| sequenceNumber | Int32 | Порядковый номер сообщения |
| attachmentName | String | Имя вложения |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [Attachment](../../../aspose.email/attachment/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchAttachmentAsync(int, string) {#fetchattachmentasync_2}

Получает указанное вложение

```csharp
public Task<Attachment> FetchAttachmentAsync(int sequenceNumber, string attachmentName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | Int32 | Порядковый номер сообщения |
| attachmentName | String | Имя вложения |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [Attachment](../../../aspose.email/attachment/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchAttachmentAsync(IConnection, int, string, CancellationToken) {#fetchattachmentasync_1}

Получает указанное вложение

```csharp
public Task<Attachment> FetchAttachmentAsync(IConnection connection, int sequenceNumber, 
    string attachmentName, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| sequenceNumber | Int32 | Порядковый номер сообщения |
| attachmentName | String | Имя вложения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [Attachment](../../../aspose.email/attachment/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchAttachmentAsync(int, string, CancellationToken) {#fetchattachmentasync_3}

Получает указанное вложение

```csharp
public Task<Attachment> FetchAttachmentAsync(int sequenceNumber, string attachmentName, 
    CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | Int32 | Порядковый номер сообщения |
| attachmentName | String | Имя вложения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [Attachment](../../../aspose.email/attachment/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


