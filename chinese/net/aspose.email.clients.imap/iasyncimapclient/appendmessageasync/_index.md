---
title: "IAsyncImapClient.AppendMessageAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。将邮件消息上传到指定的文件夹"
type: docs
weight: 20
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/appendmessageasync/
---
## IAsyncImapClient.AppendMessageAsync method

将邮件消息上传到指定的文件夹

```csharp
public Task<string> AppendMessageAsync(MailMessage message, string folderName = null, 
    IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | MailMessage | 与服务器的连接 |
| folderName | 字符串 | 接收邮件消息的文件夹 |
| message | IConnection | 要上传的邮件消息 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


