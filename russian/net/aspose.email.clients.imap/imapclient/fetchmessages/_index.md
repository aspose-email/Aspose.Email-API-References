---
title: "ImapClient.FetchMessages"
second_title: "Aspose.Email для .NET справка по API"
description: "ImapClient метод. Получает сообщения"
type: docs
weight: 680
url: /ru/net/aspose.email.clients.imap/imapclient/fetchmessages/
---
## FetchMessages(IEnumerable&lt;int&gt;) {#fetchmessages_2}

Получает сообщения

```csharp
public IList<MailMessage> FetchMessages(IEnumerable<int> sequenceNumbers)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumbers | IEnumerable`1 | Последовательные номера сообщений |

### Возвращаемое значение

Список объектов [`MailMessage`](../../../aspose.email/mailmessage/)

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessages(IEnumerable&lt;string&gt;) {#fetchmessages_3}

Получает сообщения

```csharp
public IList<MailMessage> FetchMessages(IEnumerable<string> uids)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| uids | IEnumerable`1 | Последовательные номера сообщений |

### Возвращаемое значение

Список объектов [`MailMessage`](../../../aspose.email/mailmessage/)

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessages(IConnection, IEnumerable&lt;int&gt;) {#fetchmessages}

Получает сообщения

```csharp
public IList<MailMessage> FetchMessages(IConnection connection, IEnumerable<int> sequenceNumbers)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| sequenceNumbers | IEnumerable`1 | Последовательные номера сообщений |

### Возвращаемое значение

Список объектов [`MailMessage`](../../../aspose.email/mailmessage/)

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessages(IConnection, IEnumerable&lt;string&gt;) {#fetchmessages_1}

Получает сообщения

```csharp
public IList<MailMessage> FetchMessages(IConnection connection, IEnumerable<string> uids)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| uids | IEnumerable`1 | Последовательные номера сообщений |

### Возвращаемое значение

Список объектов [`MailMessage`](../../../aspose.email/mailmessage/)

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


