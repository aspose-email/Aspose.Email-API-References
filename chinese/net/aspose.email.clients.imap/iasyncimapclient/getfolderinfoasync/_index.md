---
title: "IAsyncImapClient.GetFolderInfoAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。返回指定文件夹的信息，而不选中它"
type: docs
weight: 160
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/getfolderinfoasync/
---
## IAsyncImapClient.GetFolderInfoAsync method

在不选择的情况下返回有关指定文件夹的信息

```csharp
public Task<ImapFolderInfo> GetFolderInfoAsync(string folderName, IConnection connection = null, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | 字符串 | 与服务器的连接 |
| folderName | IConnection | 要检索信息的文件夹 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

指定的文件夹信息

### 另请参见

* class [ImapFolderInfo](../../imapfolderinfo/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


