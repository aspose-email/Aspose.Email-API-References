---
title: "SmtpClient.ForwardAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "SmtpClient 方法。转发指定的消息给收件人"
type: docs
weight: 140
url: /zh/net/aspose.email.clients.smtp/smtpclient/forwardasync/
---
## ForwardAsync(IConnection, string, string, MailMessage) {#forwardasync_4}

将指定的消息转发给收件人

```csharp
public Task ForwardAsync(IConnection connection, string sender, string recipient, 
    MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sender | 字符串 | 转发消息的发件人。 |
| 收件人 | 字符串 | 转发消息的收件人。 |
| message | MailMessage | 用于转发的消息。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(IConnection, string, MailAddressCollection, MailMessage) {#forwardasync}

将指定的消息转发给收件人

```csharp
public Task ForwardAsync(IConnection connection, string sender, MailAddressCollection recipients, 
    MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sender | 字符串 | 转发消息的发件人。 |
| 收件人 | MailAddressCollection | 转发消息的收件人。 |
| message | MailMessage | 用于转发的消息。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(string, string, MailMessage) {#forwardasync_10}

将指定的消息转发给收件人

```csharp
public Task ForwardAsync(string sender, string recipient, MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | 字符串 | 转发消息的发件人。 |
| 收件人 | 字符串 | 转发消息的收件人。 |
| message | MailMessage | 用于转发的消息。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(string, MailAddressCollection, MailMessage) {#forwardasync_6}

将指定的消息转发给收件人

```csharp
public Task ForwardAsync(string sender, MailAddressCollection recipients, MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | 字符串 | 转发消息的发件人。 |
| 收件人 | MailAddressCollection | 转发消息的收件人。 |
| message | MailMessage | 用于转发的消息。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(IConnection, string, MailAddressCollection, Stream) {#forwardasync_2}

将指定的消息转发给收件人

```csharp
public Task ForwardAsync(IConnection connection, string sender, MailAddressCollection recipients, 
    Stream messageStream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sender | 字符串 | 转发消息的发件人。 |
| 收件人 | MailAddressCollection | 转发消息的收件人。 |
| messageStream | Stream | 表示 eml 格式消息的流。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(string, MailAddressCollection, Stream) {#forwardasync_8}

将指定的消息转发给收件人

```csharp
public Task ForwardAsync(string sender, MailAddressCollection recipients, Stream messageStream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | 字符串 | 转发消息的发件人。 |
| 收件人 | MailAddressCollection | 转发消息的收件人。 |
| messageStream | Stream | 表示 eml 格式消息的流。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(IConnection, string, string, MailMessage, CancellationToken) {#forwardasync_5}

将指定的消息转发给收件人

```csharp
public Task ForwardAsync(IConnection connection, string sender, string recipient, 
    MailMessage message, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sender | 字符串 | 转发消息的发件人。 |
| 收件人 | 字符串 | 转发消息的收件人。 |
| message | MailMessage | 用于转发的消息。 |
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

## ForwardAsync(IConnection, string, MailAddressCollection, MailMessage, CancellationToken) {#forwardasync_1}

将指定的消息转发给收件人

```csharp
public Task ForwardAsync(IConnection connection, string sender, MailAddressCollection recipients, 
    MailMessage message, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sender | 字符串 | 转发消息的发件人。 |
| 收件人 | MailAddressCollection | 转发消息的收件人。 |
| message | MailMessage | 用于转发的消息。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(string, string, MailMessage, CancellationToken) {#forwardasync_11}

将指定的消息转发给收件人

```csharp
public Task ForwardAsync(string sender, string recipient, MailMessage message, 
    CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | 字符串 | 转发消息的发件人。 |
| 收件人 | 字符串 | 转发消息的收件人。 |
| message | MailMessage | 用于转发的消息。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(string, MailAddressCollection, MailMessage, CancellationToken) {#forwardasync_7}

将指定的消息转发给收件人

```csharp
public Task ForwardAsync(string sender, MailAddressCollection recipients, MailMessage message, 
    CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | 字符串 | 转发消息的发件人。 |
| 收件人 | MailAddressCollection | 转发消息的收件人。 |
| message | MailMessage | 用于转发的消息。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(IConnection, string, MailAddressCollection, Stream, CancellationToken) {#forwardasync_3}

将指定的消息转发给收件人

```csharp
public Task ForwardAsync(IConnection connection, string sender, MailAddressCollection recipients, 
    Stream messageStream, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sender | 字符串 | 转发消息的发件人。 |
| 收件人 | MailAddressCollection | 转发消息的收件人。 |
| messageStream | Stream | 表示 eml 格式消息的流。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)

---

## ForwardAsync(string, MailAddressCollection, Stream, CancellationToken) {#forwardasync_9}

将指定的消息转发给收件人

```csharp
public Task ForwardAsync(string sender, MailAddressCollection recipients, Stream messageStream, 
    CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | 字符串 | 转发消息的发件人。 |
| 收件人 | MailAddressCollection | 转发消息的收件人。 |
| messageStream | Stream | 表示 eml 格式消息的流。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)


