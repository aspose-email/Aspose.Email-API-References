---
title: "SmtpClient.Send"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод SmtpClient. Создаёт и отправляет указанное сообщение"
type: docs
weight: 170
url: /ru/net/aspose.email.clients.smtp/smtpclient/send/
---
## Send(string, string, string, string) {#send_9}

Создает и отправляет указанное сообщение.

```csharp
public void Send(string from, string recipients, string subject, string body)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| from | String | Строка, содержащая адрес отправителя сообщения. |
| recipients | String | Строка, содержащая адрес получателей. |
| тема | String | Тема сообщения. |
| тело | String | Тело сообщения. |

### См. также

* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Send(MailMessage) {#send_5}

Отправьте указанное сообщение.

```csharp
public void Send(MailMessage message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MailMessage | Объект MailMessage, представляющий электронное письмо. |

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Send(params MailMessage[]) {#send_7}

Отправьте указанное сообщение.

```csharp
public void Send(params MailMessage[] messages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| сообщения | MailMessage[] | Массив MailMessage, представляющий электронные сообщения для отправки. |

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Send(MailMessageCollection) {#send_6}

Отправьте указанную коллекцию сообщений.

```csharp
public void Send(MailMessageCollection messages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| сообщения | MailMessageCollection | Коллекция сообщений. |

### См. также

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Send(IEnumerable&lt;MailMessage&gt;) {#send_8}

Отправить указанные сообщения.

```csharp
public void Send(IEnumerable<MailMessage> messages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| сообщения | IEnumerable`1 | Объект IEnumerator, поддерживающий итерацию по сообщениям. |

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Send(IConnection, string, string, string, string) {#send_4}

Создает и отправляет указанное сообщение.

```csharp
public void Send(IConnection connection, string from, string recipients, string subject, 
    string body)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| from | String | Строка, содержащая адрес отправителя сообщения. |
| recipients | String | Строка, содержащая адрес получателей. |
| тема | String | Тема сообщения. |
| тело | String | Тело сообщения. |

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Send(IConnection, MailMessage) {#send}

Отправьте указанное сообщение.

```csharp
public void Send(IConnection connection, MailMessage message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| message | MailMessage | Объект MailMessage, представляющий электронное письмо. |

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Send(IConnection, params MailMessage[]) {#send_2}

Отправьте указанное сообщение.

```csharp
public void Send(IConnection connection, params MailMessage[] messages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| сообщения | MailMessage[] | Массив MailMessage, представляющий электронные сообщения для отправки. |

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Send(IConnection, MailMessageCollection) {#send_1}

Отправьте указанную коллекцию сообщений.

```csharp
public void Send(IConnection connection, MailMessageCollection messages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| сообщения | MailMessageCollection | Коллекция сообщений. |

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Send(IConnection, IEnumerable&lt;MailMessage&gt;) {#send_3}

Отправить указанные сообщения.

```csharp
public void Send(IConnection connection, IEnumerable<MailMessage> messages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| сообщения | IEnumerable`1 | Объект IEnumerator, поддерживающий итерацию по сообщениям. |

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)


