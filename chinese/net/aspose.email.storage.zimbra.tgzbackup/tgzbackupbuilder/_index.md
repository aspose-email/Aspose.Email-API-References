---
title: "类 TgzBackupBuilder"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Storage.Zimbra.TgzBackup.TgzBackupBuilder 类。扫描 EML 文件的目录树，并以 Zimbra 邮箱导入工具 zmmailbox importMailbox 所需的格式将其写入 GZip 压缩的 TAR 归档。"
type: docs
weight: 19530
url: /zh/net/aspose.email.storage.zimbra.tgzbackup/tgzbackupbuilder/
---
## TgzBackupBuilder class

扫描 EML 文件的目录树，并将其写入符合 Zimbra 邮箱导入工具 (`zmmailbox importMailbox`) 要求的 GZip 压缩 TAR 归档中。

```csharp
public static class TgzBackupBuilder
```

## 方法

| 名称 | 描述 |
| --- | --- |
| static [Build](../../aspose.email.storage.zimbra.tgzbackup/tgzbackupbuilder/build/#build)(MboxStorageReader, string, string) | 从 *mboxStorageReader* 读取所有消息，并将其打包到 *outputArchive* 中的可供 Zimbra 导入的 TGZ 归档。 |
| static [Build](../../aspose.email.storage.zimbra.tgzbackup/tgzbackupbuilder/build/#build_1)(string, string, string) | 递归扫描 *inputDirectory* 中的 `*.eml` 文件，并将它们打包成可在 Zimbra 中导入的 TGZ 存档，存放于 *outputArchive*。 |

## 备注

每个 EML 文件都会与伴随的 `.meta` JSON 文件一起存储，该文件携带 Zimbra 特定的元数据（项目 ID、文件夹路径、标志、发件人、摘要等）。源目录的相对子文件夹结构在存档中得以保留，以便导入后消息能够放入正确的 Zimbra 文件夹。

### 另请参见

* namespace [Aspose.Email.Storage.Zimbra.TgzBackup](../../aspose.email.storage.zimbra.tgzbackup/)
* assembly [Aspose.Email](../../)


