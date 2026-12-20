---
title: "ImapClient.FetchMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ImapClient. Получает сообщение"
type: docs
weight: 660
url: /ru/net/aspose.email.clients.imap/imapclient/fetchmessage/
---
## FetchMessage(IConnection, int) {#fetchmessage}

Получает сообщение

```csharp
public MailMessage FetchMessage(IConnection connection, int sequenceNumber)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| sequenceNumber | Int32 | Последовательный номер сообщения |

### Возвращаемое значение

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessage(IConnection, int, bool) {#fetchmessage_1}

Получает сообщение

```csharp
public MailMessage FetchMessage(IConnection connection, int sequenceNumber, bool ignoreAttachment)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| sequenceNumber | Int32 | Последовательный номер сообщения |
| ignoreAttachment | Boolean | Значение, определяющее, следует ли не загружать вложения. Если оно установлено в `true`, то загружаются только заголовки сообщения, тело сообщения и информация о вложениях. Содержимое вложения не загружается |

### Возвращаемое значение

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessage(int) {#fetchmessage_3}

Получает сообщение

```csharp
public MailMessage FetchMessage(int sequenceNumber)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | Int32 | Последовательный номер сообщения |

### Возвращаемое значение

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessage(int, bool) {#fetchmessage_4}

Получает сообщение

```csharp
public MailMessage FetchMessage(int sequenceNumber, bool ignoreAttachment)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | Int32 | Последовательный номер сообщения |
| ignoreAttachment | Boolean | Значение, определяющее, следует ли не загружать вложения. Если оно установлено в `true`, то загружаются только заголовки сообщения, тело сообщения и информация о вложениях. Содержимое вложения не загружается |

### Возвращаемое значение

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessage(IConnection, string) {#fetchmessage_2}

Получает сообщение

```csharp
public MailMessage FetchMessage(IConnection connection, string uniqueId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| uniqueId | String | Уникальный идентификатор сообщения |

### Возвращаемое значение

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessage(string) {#fetchmessage_5}

Получает сообщение

```csharp
public MailMessage FetchMessage(string uniqueId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | String | Уникальный идентификатор сообщения |

### Возвращаемое значение

[`MailMessage`](../../../aspose.email/mailmessage/) that represents e-mail message

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


