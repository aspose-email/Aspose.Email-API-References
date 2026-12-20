---
title: "IAsyncImapClient.BackupAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。备份指定文件夹的内容"
type: docs
weight: 40
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/backupasync/
---
## BackupAsync(ImapFolderInfoCollection, Stream, BackupSettings, IConnection, CancellationToken) {#backupasync}

备份指定文件夹的内容

```csharp
public Task BackupAsync(ImapFolderInfoCollection folders, Stream stream, BackupSettings options, 
    IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | ImapFolderInfoCollection | 与服务器的连接 |
| 文件夹 | Stream | 要备份的文件夹 |
| stream | BackupSettings | 用于写入的流 |
| options | IConnection | 备份选项 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapFolderInfoCollection](../../imapfolderinfocollection/)
* class [BackupSettings](../../backupsettings/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)

---

## BackupAsync(ImapFolderInfoCollection, string, BackupSettings, IConnection, CancellationToken) {#backupasync_1}

备份指定文件夹的内容

```csharp
public Task BackupAsync(ImapFolderInfoCollection folders, string fileName, BackupSettings options, 
    IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | ImapFolderInfoCollection | 与服务器的连接 |
| 文件夹 | 字符串 | 要备份的文件夹 |
| fileName | BackupSettings | 个人存储文件的路径 |
| options | IConnection | 备份选项 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapFolderInfoCollection](../../imapfolderinfocollection/)
* class [BackupSettings](../../backupsettings/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


