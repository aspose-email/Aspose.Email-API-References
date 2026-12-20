---
title: "IAsyncImapClient.UnsubscribeFolderAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。发送 UNSUBSCRIBE 命令，将指定的邮箱名称从服务器的活动邮箱集合中移除"
type: docs
weight: 420
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/unsubscribefolderasync/
---
## IAsyncImapClient.UnsubscribeFolderAsync method

发送 UNSUBSCRIBE 命令，将指定的邮箱名称从服务器的 "active" 邮箱集合中移除。

```csharp
public Task UnsubscribeFolderAsync(string folderName, IConnection connection = null, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | 字符串 | 与服务器的连接 |
| folderName | IConnection | 文件夹的名称 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


