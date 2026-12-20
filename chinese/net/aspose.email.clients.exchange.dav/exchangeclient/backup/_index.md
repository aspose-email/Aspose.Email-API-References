---
title: "ExchangeClient.Backup"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ExchangeClient 方法。备份指定文件夹的内容"
type: docs
weight: 100
url: /zh/net/aspose.email.clients.exchange.dav/exchangeclient/backup/
---
## Backup(ExchangeFolderInfoCollection, string, BackupOptions) {#backup_1}

备份指定文件夹的内容

```csharp
public void Backup(ExchangeFolderInfoCollection folders, string fileName, BackupOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | ExchangeFolderInfoCollection | 要备份的文件夹 |
| fileName | 字符串 | 个人存储文件的路径 |
| options | BackupOptions | 备份选项 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | 当 *fileName* 为 `null` 或 `empty` 时 |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folders* 为 `null` |

### 另请参见

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* enum [BackupOptions](../../../aspose.email.storage.pst/backupoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## Backup(ExchangeFolderInfoCollection, Stream, BackupOptions) {#backup}

备份指定文件夹的内容

```csharp
public void Backup(ExchangeFolderInfoCollection folders, Stream stream, BackupOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | ExchangeFolderInfoCollection | 要备份的文件夹 |
| stream | Stream | 用于写入的流 |
| options | BackupOptions | 备份选项 |

### 异常

| 异常 | 条件 |
| --- | --- |
| NotSupportedException | 给定的流不支持写入 |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folders* 或 *stream* 为 `null` |

### 另请参见

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* enum [BackupOptions](../../../aspose.email.storage.pst/backupoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


