---
title: "IAsyncEwsClient.BackupAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。备份指定文件夹的内容"
type: docs
weight: 50
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/backupasync/
---
## BackupAsync(ExchangeFolderInfoCollection, string, BackupOptions, CancellationToken) {#backupasync_1}

备份指定文件夹的内容。

```csharp
public Task BackupAsync(ExchangeFolderInfoCollection folders, string fileName, 
    BackupOptions options, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | ExchangeFolderInfoCollection | 要备份的文件夹集合。 |
| fileName | 字符串 | 个人存储文件的路径。 |
| options | BackupOptions | 备份选项。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *fileName* 为 `null` 或 `empty`。 |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folders* 为 `null`。 |

### 另请参见

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* enum [BackupOptions](../../../aspose.email.storage.pst/backupoptions/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)

---

## BackupAsync(ExchangeFolderInfoCollection, Stream, BackupOptions, CancellationToken) {#backupasync}

备份指定文件夹的内容。

```csharp
public Task BackupAsync(ExchangeFolderInfoCollection folders, Stream stream, BackupOptions options, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | ExchangeFolderInfoCollection | 要备份的文件夹集合。 |
| stream | Stream | 用于写入的流。 |
| options | BackupOptions | 备份选项。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| NotSupportedException | 给定的流不支持写入。 |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folders* 或 *stream* 为 `null`。 |

### 另请参见

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* enum [BackupOptions](../../../aspose.email.storage.pst/backupoptions/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


