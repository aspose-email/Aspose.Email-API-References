---
title: "IAsyncImapClient.AppendMessagesAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。将邮件消息上传到当前文件夹"
type: docs
weight: 30
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/appendmessagesasync/
---
## IAsyncImapClient.AppendMessagesAsync method

将邮件消息上传到当前文件夹

```csharp
public Task<AppendMessagesResult> AppendMessagesAsync(IEnumerable<MailMessage> messages, 
    string folderName = null, IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IEnumerable`1 | 与服务器的连接 |
| folderName | 字符串 | 接收邮件消息的文件夹 |
| 消息 | IConnection | 待上传的电子邮件消息枚举 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [AppendMessagesResult](../../appendmessagesresult/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


