---
title: "SmtpClient.SendAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "SmtpClient 方法。创建并发送指定的消息"
type: docs
weight: 180
url: /zh/net/aspose.email.clients.smtp/smtpclient/sendasync/
---
## SendAsync(string, string, string, string) {#sendasync_18}

创建并发送指定的消息。

```csharp
public Task SendAsync(string from, string recipients, string subject, string body)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 发件人 | 字符串 | 包含邮件发送者地址的字符串。 |
| 收件人 | 字符串 | 包含收件人地址的字符串。 |
| 主题 | 字符串 | 邮件的主题。 |
| 正文 | 字符串 | 邮件的正文。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(MailMessage) {#sendasync_11}

发送指定的消息。

```csharp
public Task SendAsync(MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MailMessage | 表示电子邮件的 MailMessage。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(params MailMessage[]) {#sendasync_15}

发送指定的消息。

```csharp
public Task SendAsync(params MailMessage[] messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | MailMessage[] | 表示要发送的电子邮件的 MailMessage 数组。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(MailMessageCollection) {#sendasync_13}

发送指定的消息集合。

```csharp
public Task SendAsync(MailMessageCollection messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | MailMessageCollection | 消息的集合。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IEnumerable&lt;MailMessage&gt;) {#sendasync_16}

发送指定的消息。

```csharp
public Task SendAsync(IEnumerable<MailMessage> messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | IEnumerable`1 | 支持消息迭代的 IEnumerator。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, string, string, string, string) {#sendasync_7}

创建并发送指定的消息。

```csharp
public Task SendAsync(IConnection connection, string from, string recipients, string subject, 
    string body)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 发件人 | 字符串 | 包含邮件发送者地址的字符串。 |
| 收件人 | 字符串 | 包含收件人地址的字符串。 |
| 主题 | 字符串 | 邮件的主题。 |
| 正文 | 字符串 | 邮件的正文。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, MailMessage) {#sendasync}

发送指定的消息。

```csharp
public Task SendAsync(IConnection connection, MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| message | MailMessage | 表示电子邮件的 MailMessage。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, params MailMessage[]) {#sendasync_4}

发送指定的消息。

```csharp
public Task SendAsync(IConnection connection, params MailMessage[] messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 消息 | MailMessage[] | 表示要发送的电子邮件的 MailMessage 数组。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, MailMessageCollection) {#sendasync_2}

发送指定的消息集合。

```csharp
public Task SendAsync(IConnection connection, MailMessageCollection messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 消息 | MailMessageCollection | 消息的集合。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, IEnumerable&lt;MailMessage&gt;) {#sendasync_5}

发送指定的消息。

```csharp
public Task SendAsync(IConnection connection, IEnumerable<MailMessage> messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 消息 | IEnumerable`1 | 支持消息迭代的 IEnumerator。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(string, string, string, string, CancellationToken) {#sendasync_19}

创建并发送指定的消息。

```csharp
public Task SendAsync(string from, string recipients, string subject, string body, 
    CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 发件人 | 字符串 | 包含邮件发送者地址的字符串。 |
| 收件人 | 字符串 | 包含收件人地址的字符串。 |
| 主题 | 字符串 | 邮件的主题。 |
| 正文 | 字符串 | 邮件的正文。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(MailMessage, CancellationToken) {#sendasync_12}

发送指定的消息。

```csharp
public Task SendAsync(MailMessage message, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MailMessage | 表示电子邮件的 MailMessage。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(CancellationToken, params MailMessage[]) {#sendasync_20}

发送指定的消息。

```csharp
public Task SendAsync(CancellationToken token, params MailMessage[] messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |
| 消息 | MailMessage[] | 表示要发送的电子邮件的 MailMessage 数组。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(MailMessageCollection, CancellationToken) {#sendasync_14}

发送指定的消息集合。

```csharp
public Task SendAsync(MailMessageCollection messages, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | MailMessageCollection | 消息的集合。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IEnumerable&lt;MailMessage&gt;, CancellationToken) {#sendasync_17}

发送指定的消息。

```csharp
public Task SendAsync(IEnumerable<MailMessage> messages, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | IEnumerable`1 | 支持消息迭代的 IEnumerator。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, string, string, string, string, CancellationToken) {#sendasync_8}

创建并发送指定的消息。

```csharp
public Task SendAsync(IConnection connection, string from, string recipients, string subject, 
    string body, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 发件人 | 字符串 | 包含邮件发送者地址的字符串。 |
| 收件人 | 字符串 | 包含收件人地址的字符串。 |
| 主题 | 字符串 | 邮件的主题。 |
| 正文 | 字符串 | 邮件的正文。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, MailMessage, CancellationToken) {#sendasync_1}

发送指定的消息。

```csharp
public Task SendAsync(IConnection connection, MailMessage message, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| message | MailMessage | 表示电子邮件的 MailMessage。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, CancellationToken, params MailMessage[]) {#sendasync_9}

发送指定的消息。

```csharp
public Task SendAsync(IConnection connection, CancellationToken token, 
    params MailMessage[] messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |
| 消息 | MailMessage[] | 表示要发送的电子邮件的 MailMessage 数组。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, MailMessageCollection, CancellationToken) {#sendasync_3}

发送指定的消息集合。

```csharp
public Task SendAsync(IConnection connection, MailMessageCollection messages, 
    CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 消息 | MailMessageCollection | 消息的集合。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(IConnection, IEnumerable&lt;MailMessage&gt;, CancellationToken) {#sendasync_6}

发送指定的消息。

```csharp
public Task SendAsync(IConnection connection, IEnumerable<MailMessage> messages, 
    CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 消息 | IEnumerable`1 | 支持消息迭代的 IEnumerator。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(SmtpSend) {#sendasync_10}

```csharp
public Task SendAsync(SmtpSend parameters)
```

### 另请参见

* class [SmtpSend](../../../aspose.email.clients.smtp.models/smtpsend/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)


