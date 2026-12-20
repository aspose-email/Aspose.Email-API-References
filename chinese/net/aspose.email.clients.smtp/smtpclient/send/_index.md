---
title: "SmtpClient.Send"
second_title: "Aspose.Email 的 .NET API 参考"
description: "SmtpClient 方法。创建并发送指定的消息"
type: docs
weight: 170
url: /zh/net/aspose.email.clients.smtp/smtpclient/send/
---
## Send(string, string, string, string) {#send_9}

创建并发送指定的消息。

```csharp
public void Send(string from, string recipients, string subject, string body)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 发件人 | 字符串 | 包含邮件发送者地址的字符串。 |
| 收件人 | 字符串 | 包含收件人地址的字符串。 |
| 主题 | 字符串 | 邮件的主题。 |
| 正文 | 字符串 | 邮件的正文。 |

### 另请参见

* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Send(MailMessage) {#send_5}

发送指定的消息。

```csharp
public void Send(MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MailMessage | 表示电子邮件的 MailMessage。 |

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Send(params MailMessage[]) {#send_7}

发送指定的消息。

```csharp
public void Send(params MailMessage[] messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | MailMessage[] | 表示要发送的电子邮件的 MailMessage 数组。 |

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Send(MailMessageCollection) {#send_6}

发送指定的消息集合。

```csharp
public void Send(MailMessageCollection messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | MailMessageCollection | 消息的集合。 |

### 另请参见

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Send(IEnumerable&lt;MailMessage&gt;) {#send_8}

发送指定的消息。

```csharp
public void Send(IEnumerable<MailMessage> messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | IEnumerable`1 | 支持消息迭代的 IEnumerator。 |

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Send(IConnection, string, string, string, string) {#send_4}

创建并发送指定的消息。

```csharp
public void Send(IConnection connection, string from, string recipients, string subject, 
    string body)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 发件人 | 字符串 | 包含邮件发送者地址的字符串。 |
| 收件人 | 字符串 | 包含收件人地址的字符串。 |
| 主题 | 字符串 | 邮件的主题。 |
| 正文 | 字符串 | 邮件的正文。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Send(IConnection, MailMessage) {#send}

发送指定的消息。

```csharp
public void Send(IConnection connection, MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| message | MailMessage | 表示电子邮件的 MailMessage。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Send(IConnection, params MailMessage[]) {#send_2}

发送指定的消息。

```csharp
public void Send(IConnection connection, params MailMessage[] messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 消息 | MailMessage[] | 表示要发送的电子邮件的 MailMessage 数组。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Send(IConnection, MailMessageCollection) {#send_1}

发送指定的消息集合。

```csharp
public void Send(IConnection connection, MailMessageCollection messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 消息 | MailMessageCollection | 消息的集合。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## Send(IConnection, IEnumerable&lt;MailMessage&gt;) {#send_3}

发送指定的消息。

```csharp
public void Send(IConnection connection, IEnumerable<MailMessage> messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 消息 | IEnumerable`1 | 支持消息迭代的 IEnumerator。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)


