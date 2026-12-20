---
title: "IAsyncImapClient.FetchAttachmentAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。获取指定的附件"
type: docs
weight: 140
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/fetchattachmentasync/
---
## IAsyncImapClient.FetchAttachmentAsync method

获取指定的附件。

```csharp
public Task<Attachment> FetchAttachmentAsync(int sequenceNumber, string attachmentName, 
    IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | Int32 | 连接到服务器。 |
| sequenceNumber | 字符串 | 消息的序列号。 |
| attachmentName | IConnection | 附件的名称。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

[`Attachment`](../../../aspose.email/attachment/) that represents the attachment.

### 另请参见

* class [Attachment](../../../aspose.email/attachment/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


