---
title: "SmtpClient.Forward"
second_title: "Aspose.Email 的 .NET API 参考"
description: "SmtpClient 方法。转发指定的消息给收件人"
type: docs
weight: 130
url: /zh/net/aspose.email.clients.smtp/smtpclient/forward/
---
## Forward(IConnection, string, string, MailMessage) {#forward_2}

将指定的消息转发给收件人

```csharp
public void Forward(IConnection connection, string sender, string recipient, MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sender | 字符串 | 转发消息的发件人。 |
| 收件人 | 字符串 | 转发消息的收件人。 |
| message | MailMessage | 用于转发的消息。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Forward(IConnection, string, MailAddressCollection, MailMessage) {#forward}

将指定的消息转发给收件人

```csharp
public void Forward(IConnection connection, string sender, MailAddressCollection recipients, 
    MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sender | 字符串 | 转发消息的发件人。 |
| 收件人 | MailAddressCollection | 转发消息的收件人。 |
| message | MailMessage | 用于转发的消息。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Forward(string, string, MailMessage) {#forward_5}

将指定的消息转发给收件人

```csharp
public void Forward(string sender, string recipient, MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | 字符串 | 转发消息的发件人。 |
| 收件人 | 字符串 | 转发消息的收件人。 |
| message | MailMessage | 用于转发的消息。 |

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Forward(string, MailAddressCollection, MailMessage) {#forward_3}

将指定的消息转发给收件人

```csharp
public void Forward(string sender, MailAddressCollection recipients, MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | 字符串 | 转发消息的发件人。 |
| 收件人 | MailAddressCollection | 转发消息的收件人。 |
| message | MailMessage | 用于转发的消息。 |

### 另请参见

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Forward(IConnection, string, MailAddressCollection, Stream) {#forward_1}

将指定的消息转发给收件人

```csharp
public void Forward(IConnection connection, string sender, MailAddressCollection recipients, 
    Stream messageStream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sender | 字符串 | 转发消息的发件人。 |
| 收件人 | MailAddressCollection | 转发消息的收件人。 |
| messageStream | Stream | 表示 eml 格式消息的流。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Forward(string, MailAddressCollection, Stream) {#forward_4}

将指定的消息转发给收件人

```csharp
public void Forward(string sender, MailAddressCollection recipients, Stream messageStream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | 字符串 | 转发消息的发件人。 |
| 收件人 | MailAddressCollection | 转发消息的收件人。 |
| messageStream | Stream | 表示 eml 格式消息的流。 |

### 另请参见

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)


