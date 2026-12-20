---
title: "SmtpClient.Forward"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод SmtpClient. Пересылает указанное сообщение получателю"
type: docs
weight: 130
url: /ru/net/aspose.email.clients.smtp/smtpclient/forward/
---
## Forward(IConnection, string, string, MailMessage) {#forward_2}

Пересылает указанное сообщение получателю

```csharp
public void Forward(IConnection connection, string sender, string recipient, MailMessage message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| sender | String | Отправитель пересылаемого сообщения. |
| recipient | String | Получатель пересланного сообщения. |
| message | MailMessage | Сообщение для пересылки. |

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Forward(IConnection, string, MailAddressCollection, MailMessage) {#forward}

Пересылает указанное сообщение получателю

```csharp
public void Forward(IConnection connection, string sender, MailAddressCollection recipients, 
    MailMessage message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| sender | String | Отправитель пересылаемого сообщения. |
| recipients | MailAddressCollection | Получатели пересланного сообщения. |
| message | MailMessage | Сообщение для пересылки. |

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Forward(string, string, MailMessage) {#forward_5}

Пересылает указанное сообщение получателю

```csharp
public void Forward(string sender, string recipient, MailMessage message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sender | String | Отправитель пересылаемого сообщения. |
| recipient | String | Получатель пересланного сообщения. |
| message | MailMessage | Сообщение для пересылки. |

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Forward(string, MailAddressCollection, MailMessage) {#forward_3}

Пересылает указанное сообщение получателю

```csharp
public void Forward(string sender, MailAddressCollection recipients, MailMessage message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sender | String | Отправитель пересылаемого сообщения. |
| recipients | MailAddressCollection | Получатели пересланного сообщения. |
| message | MailMessage | Сообщение для пересылки. |

### См. также

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Forward(IConnection, string, MailAddressCollection, Stream) {#forward_1}

Пересылает указанное сообщение получателю

```csharp
public void Forward(IConnection connection, string sender, MailAddressCollection recipients, 
    Stream messageStream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| sender | String | Отправитель пересылаемого сообщения. |
| recipients | MailAddressCollection | Получатели пересланного сообщения. |
| messageStream | Stream | Поток, представляющий сообщение в формате eml. |

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Forward(string, MailAddressCollection, Stream) {#forward_4}

Пересылает указанное сообщение получателю

```csharp
public void Forward(string sender, MailAddressCollection recipients, Stream messageStream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sender | String | Отправитель пересылаемого сообщения. |
| recipients | MailAddressCollection | Получатели пересланного сообщения. |
| messageStream | Stream | Поток, представляющий сообщение в формате eml. |

### См. также

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)


