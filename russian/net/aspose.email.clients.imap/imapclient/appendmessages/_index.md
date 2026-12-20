---
title: "ImapClient.AppendMessages"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ImapClient. Загружает почтовое сообщение в текущую папку. Если текущая папка не указана, используется папка по умолчанию"
type: docs
weight: 390
url: /ru/net/aspose.email.clients.imap/imapclient/appendmessages/
---
## AppendMessages(IConnection, IEnumerable&lt;MailMessage&gt;) {#appendmessages}

Загружает почтовое сообщение в текущую папку. Если текущая папка не указана, используется папка по умолчанию.

```csharp
public AppendMessagesResult AppendMessages(IConnection connection, 
    IEnumerable<MailMessage> messages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| сообщения | IEnumerable`1 | Перечисление электронных сообщений для загрузки |

### Возвращаемое значение

Уникальный идентификатор добавленного сообщения

### См. также

* class [AppendMessagesResult](../../appendmessagesresult/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessages(IConnection, string, IEnumerable&lt;MailMessage&gt;) {#appendmessages_1}

Загружает почтовое сообщение в указанную папку

```csharp
public AppendMessagesResult AppendMessages(IConnection connection, string folderName, 
    IEnumerable<MailMessage> messages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| folderName | String | Папка, которая получит почтовое сообщение |
| сообщения | IEnumerable`1 | Перечисление электронных сообщений для загрузки |

### Возвращаемое значение

Уникальный идентификатор добавленного сообщения

### См. также

* class [AppendMessagesResult](../../appendmessagesresult/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessages(IEnumerable&lt;MailMessage&gt;) {#appendmessages_2}

Загружает почтовое сообщение в текущую папку. Если текущая папка не указана, используется папка по умолчанию.

```csharp
public AppendMessagesResult AppendMessages(IEnumerable<MailMessage> messages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| сообщения | IEnumerable`1 | Перечисление электронных сообщений для загрузки |

### Возвращаемое значение

Уникальный идентификатор добавленного сообщения

### См. также

* class [AppendMessagesResult](../../appendmessagesresult/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessages(string, IEnumerable&lt;MailMessage&gt;) {#appendmessages_3}

Загружает почтовое сообщение в указанную папку

```csharp
public AppendMessagesResult AppendMessages(string folderName, IEnumerable<MailMessage> messages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderName | String | Папка, которая получит почтовое сообщение |
| сообщения | IEnumerable`1 | Перечисление электронных сообщений для загрузки |

### Возвращаемое значение

Уникальный идентификатор добавленного сообщения

### См. также

* class [AppendMessagesResult](../../appendmessagesresult/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


