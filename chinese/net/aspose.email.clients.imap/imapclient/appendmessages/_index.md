---
title: "ImapClient.AppendMessages"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。将邮件消息上传到当前文件夹。如果未指定当前文件夹，则使用默认文件夹"
type: docs
weight: 390
url: /zh/net/aspose.email.clients.imap/imapclient/appendmessages/
---
## AppendMessages(IConnection, IEnumerable&lt;MailMessage&gt;) {#appendmessages}

将邮件消息上传到当前文件夹。如果未指定当前文件夹，则使用默认文件夹。

```csharp
public AppendMessagesResult AppendMessages(IConnection connection, 
    IEnumerable<MailMessage> messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 消息 | IEnumerable`1 | 待上传的电子邮件消息枚举 |

### 返回值

已追加消息的唯一标识符

### 另请参见

* class [AppendMessagesResult](../../appendmessagesresult/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessages(IConnection, string, IEnumerable&lt;MailMessage&gt;) {#appendmessages_1}

将邮件消息上传到指定的文件夹

```csharp
public AppendMessagesResult AppendMessages(IConnection connection, string folderName, 
    IEnumerable<MailMessage> messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| folderName | 字符串 | 接收邮件消息的文件夹 |
| 消息 | IEnumerable`1 | 待上传的电子邮件消息枚举 |

### 返回值

已追加消息的唯一标识符

### 另请参见

* class [AppendMessagesResult](../../appendmessagesresult/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessages(IEnumerable&lt;MailMessage&gt;) {#appendmessages_2}

将邮件消息上传到当前文件夹。如果未指定当前文件夹，则使用默认文件夹。

```csharp
public AppendMessagesResult AppendMessages(IEnumerable<MailMessage> messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | IEnumerable`1 | 待上传的电子邮件消息枚举 |

### 返回值

已追加消息的唯一标识符

### 另请参见

* class [AppendMessagesResult](../../appendmessagesresult/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessages(string, IEnumerable&lt;MailMessage&gt;) {#appendmessages_3}

将邮件消息上传到指定的文件夹

```csharp
public AppendMessagesResult AppendMessages(string folderName, IEnumerable<MailMessage> messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderName | 字符串 | 接收邮件消息的文件夹 |
| 消息 | IEnumerable`1 | 待上传的电子邮件消息枚举 |

### 返回值

已追加消息的唯一标识符

### 另请参见

* class [AppendMessagesResult](../../appendmessagesresult/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


