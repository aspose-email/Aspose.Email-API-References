---
title: "IAsyncImapClient.UnselectFolderAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。取消选中当前已选中的文件夹。如果 doNotExpunge 属性为 true，则所有标记为已删除的消息将被移除；否则删除操作被取消。请注意，此操作仅在服务器支持 RFC3691 时有效。查看更多 https//tools.ietf.org/html/rfc3691"
type: docs
weight: 410
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/unselectfolderasync/
---
## IAsyncImapClient.UnselectFolderAsync method

取消选中当前已选的文件夹。如果 doNotExpunge 属性为 true，则所有标记为已删除的邮件将被移除；否则删除操作被取消。请注意，此操作仅在服务器支持 RFC3691 时有效。查看更多 https://tools.ietf.org/html/rfc3691

```csharp
public Task UnselectFolderAsync(bool doNotExpunge = false, IConnection connection = null, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | 布尔 | 与服务器的连接 |
| doNotExpunge | IConnection | 指定是否应删除标记为已删除的消息。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


