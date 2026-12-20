---
title: "TgzBackupBuilder.Build"
second_title: "Aspose.Email 的 .NET API 参考"
description: "TgzBackupBuilder 方法。递归扫描 inputDirectory 中的 .eml 文件，并将它们打包到 outputArchive 处的可供 Zimbra 导入的 TGZ 归档中"
type: docs
weight: 10
url: /zh/net/aspose.email.storage.zimbra.tgzbackup/tgzbackupbuilder/build/
---
## Build(string, string, string) {#build_1}

递归扫描 *inputDirectory* 中的 `*.eml` 文件，并将它们打包成可在 Zimbra 中导入的 TGZ 存档，存放于 *outputArchive*。

```csharp
public static BuildResult Build(string inputDirectory, string outputArchive, string rootFolderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| inputDirectory | 字符串 | 包含源 EML 文件的文件夹的绝对或相对路径。子文件夹会被包含，且它们的相对路径在归档中得以保留。 |
| outputArchive | 字符串 | 要创建的 `.tgz` 文件的路径。如果文件已存在，将被覆盖。调用此方法前必须确保父目录已存在。 |
| rootFolderName | 字符串 | 归档内顶层文件夹的名称（例如 `\"Imported\"`）。这将成为所有消息导入所在的 Zimbra 邮箱根目录。 |

### 返回值

一个包含成功写入消息计数和每个文件错误列表的 [`BuildResult`](../../buildresult/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| IOException | 如果无法创建输出文件或无法读取输入目录，则抛出此异常。 |

## 备注

对于每个 EML 文件，方法按以下顺序向 TAR 流写入两个条目：

1. 一个包含 Zimbra 元数据（日期、主题、发件人、摘要等）的 `.meta` JSON 文件。
2. 归一化后的 EML 文件本身。

无法解析的文件将被跳过；错误记录在 [`Errors`](../../buildresult/errors/) 中。

### 另请参见

* class [BuildResult](../../buildresult/)
* class [TgzBackupBuilder](../)
* namespace [Aspose.Email.Storage.Zimbra.TgzBackup](../../tgzbackupbuilder/)
* assembly [Aspose.Email](../../../)

---

## Build(MboxStorageReader, string, string) {#build}

从 *mboxStorageReader* 读取所有消息，并将其打包到 *outputArchive* 中的可供 Zimbra 导入的 TGZ 归档。

```csharp
public static BuildResult Build(MboxStorageReader mboxStorageReader, string outputArchive, 
    string rootFolderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mboxStorageReader | MboxStorageReader | 一个打开的 mbox 读取器，定位在第一条消息。 |
| outputArchive | 字符串 | 要创建的 `.tgz` 文件的路径（如果已存在则覆盖）。 |
| rootFolderName | 字符串 | 接收消息的 Zimbra 文件夹的名称。 |

## 备注

mbox 文件没有文件夹结构，因此所有消息都直接放在 *rootFolderName* 下。当消息没有 Date 头时，使用 mbox \"From \" 分隔行中的日期；如果无法解析，则使用当前时间。此方法不会释放读取器。

### 另请参见

* class [BuildResult](../../buildresult/)
* class [MboxStorageReader](../../../aspose.email.storage.mbox/mboxstoragereader/)
* class [TgzBackupBuilder](../)
* namespace [Aspose.Email.Storage.Zimbra.TgzBackup](../../tgzbackupbuilder/)
* assembly [Aspose.Email](../../../)


