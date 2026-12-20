---
title: "IAsyncImapClient.ExistFolderAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。检查此文件夹是否存在"
type: docs
weight: 130
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/existfolderasync/
---
## IAsyncImapClient.ExistFolderAsync method

检查此文件夹是否存在

```csharp
public Task<bool> ExistFolderAsync(string folderName, IConnection connection = null, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | 字符串 | 与服务器的连接 |
| folderName | IConnection | 文件夹的名称 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

如果文件夹存在则返回 true，否则返回 false

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


