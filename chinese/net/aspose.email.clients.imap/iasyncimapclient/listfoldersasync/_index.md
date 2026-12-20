---
title: "IAsyncImapClient.ListFoldersAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。获取指定文件夹中的子文件夹列表"
type: docs
weight: 220
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/listfoldersasync/
---
## IAsyncImapClient.ListFoldersAsync method

获取指定文件夹中的子文件夹列表

```csharp
public Task<ImapFolderInfoCollection> ListFoldersAsync(string parentFolder = null, 
    bool loadFullInfo = false, ListFoldersOptions options = ListFoldersOptions.None, 
    ListFoldersReturnOptions returnOptions = ListFoldersReturnOptions.None, 
    IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolder | 字符串 | 文件夹的名称 |
| loadFullInfo | 布尔 | 如果为 true，表示应完整地从服务器检索文件夹信息；否则仅检索文件夹名称。 |
| options | ListFoldersOptions | 操作选项 |
| returnOptions | ListFoldersReturnOptions | 返回操作选项 |
| 连接 | IConnection | 与服务器的连接 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapFolderInfoCollection](../../imapfolderinfocollection/)
* enum [ListFoldersOptions](../../listfoldersoptions/)
* enum [ListFoldersReturnOptions](../../listfoldersreturnoptions/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


