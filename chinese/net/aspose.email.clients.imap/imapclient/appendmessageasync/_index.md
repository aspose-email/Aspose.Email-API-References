---
title: "ImapClient.AppendMessageAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。将邮件消息上传到当前文件夹。如果未指定当前文件夹，则使用默认文件夹"
type: docs
weight: 380
url: /zh/net/aspose.email.clients.imap/imapclient/appendmessageasync/
---
## AppendMessageAsync(IConnection, MailMessage) {#appendmessageasync}

将邮件消息上传到当前文件夹。如果未指定当前文件夹，则使用默认文件夹。

```csharp
public Task<string> AppendMessageAsync(IConnection connection, MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| message | MailMessage | 要上传的邮件消息 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(IConnection, string, MailMessage) {#appendmessageasync_3}

将邮件消息上传到指定的文件夹

```csharp
public Task<string> AppendMessageAsync(IConnection connection, string folderName, 
    MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| folderName | 字符串 | 接收邮件消息的文件夹 |
| message | MailMessage | 要上传的邮件消息 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(IConnection, string) {#appendmessageasync_2}

将邮件消息上传到当前文件夹。如果未指定当前文件夹，则使用默认文件夹。

```csharp
public Task<string> AppendMessageAsync(IConnection connection, string fileName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| fileName | 字符串 | 将要上传的邮件消息的文件名 (*.eml) |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(IConnection, string, string) {#appendmessageasync_5}

将邮件消息上传到指定的文件夹

```csharp
public Task<string> AppendMessageAsync(IConnection connection, string folderName, string fileName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| folderName | 字符串 | 接收邮件消息的文件夹 |
| fileName | 字符串 | 将要上传的邮件消息的文件名 (*.eml) |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(MailMessage) {#appendmessageasync_8}

将邮件消息上传到当前文件夹。如果未指定当前文件夹，则使用默认文件夹。

```csharp
public Task<string> AppendMessageAsync(MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MailMessage | 要上传的邮件消息 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(string, MailMessage) {#appendmessageasync_11}

将邮件消息上传到指定的文件夹

```csharp
public Task<string> AppendMessageAsync(string folderName, MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderName | 字符串 | 接收邮件消息的文件夹 |
| message | MailMessage | 要上传的邮件消息 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(string) {#appendmessageasync_10}

将邮件消息上传到当前文件夹。如果未指定当前文件夹，则使用默认文件夹。

```csharp
public Task<string> AppendMessageAsync(string fileName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 将要上传的邮件消息的文件名 (*.eml) |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(string, string) {#appendmessageasync_13}

将邮件消息上传到指定的文件夹

```csharp
public Task<string> AppendMessageAsync(string folderName, string fileName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderName | 字符串 | 接收邮件消息的文件夹 |
| fileName | 字符串 | 将要上传的邮件消息的文件名 (*.eml) |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(IConnection, MailMessage, CancellationToken) {#appendmessageasync_1}

将邮件消息上传到当前文件夹。如果未指定当前文件夹，则使用默认文件夹。

```csharp
public Task<string> AppendMessageAsync(IConnection connection, MailMessage message, 
    CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| message | MailMessage | 要上传的邮件消息 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(IConnection, string, MailMessage, CancellationToken) {#appendmessageasync_4}

将邮件消息上传到指定的文件夹

```csharp
public Task<string> AppendMessageAsync(IConnection connection, string folderName, 
    MailMessage message, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| folderName | 字符串 | 接收邮件消息的文件夹 |
| message | MailMessage | 要上传的邮件消息 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(IConnection, string, CancellationToken) {#appendmessageasync_7}

将邮件消息上传到当前文件夹。如果未指定当前文件夹，则使用默认文件夹。

```csharp
public Task<string> AppendMessageAsync(IConnection connection, string fileName, 
    CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| fileName | 字符串 | 将要上传的邮件消息的文件名 (*.eml) |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(IConnection, string, string, CancellationToken) {#appendmessageasync_6}

将邮件消息上传到指定的文件夹

```csharp
public Task<string> AppendMessageAsync(IConnection connection, string folderName, string fileName, 
    CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| folderName | 字符串 | 接收邮件消息的文件夹 |
| fileName | 字符串 | 将要上传的邮件消息的文件名 (*.eml) |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(MailMessage, CancellationToken) {#appendmessageasync_9}

将邮件消息上传到当前文件夹。如果未指定当前文件夹，则使用默认文件夹。

```csharp
public Task<string> AppendMessageAsync(MailMessage message, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MailMessage | 要上传的邮件消息 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(string, MailMessage, CancellationToken) {#appendmessageasync_12}

将邮件消息上传到指定的文件夹

```csharp
public Task<string> AppendMessageAsync(string folderName, MailMessage message, 
    CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderName | 字符串 | 接收邮件消息的文件夹 |
| message | MailMessage | 要上传的邮件消息 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(string, CancellationToken) {#appendmessageasync_15}

将邮件消息上传到当前文件夹。如果未指定当前文件夹，则使用默认文件夹。

```csharp
public Task<string> AppendMessageAsync(string fileName, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 将要上传的邮件消息的文件名 (*.eml) |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(string, string, CancellationToken) {#appendmessageasync_14}

将邮件消息上传到指定的文件夹

```csharp
public Task<string> AppendMessageAsync(string folderName, string fileName, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderName | 字符串 | 接收邮件消息的文件夹 |
| fileName | 字符串 | 将要上传的邮件消息的文件名 (*.eml) |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


