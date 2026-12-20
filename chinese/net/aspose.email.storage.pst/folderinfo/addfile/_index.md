---
title: "FolderInfo.AddFile"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FolderInfo 方法。将文件添加到文件夹中，作为具有指定消息类的新项。"
type: docs
weight: 130
url: /zh/net/aspose.email.storage.pst/folderinfo/addfile/
---
## FolderInfo.AddFile method

将文件添加到文件夹中，作为具有指定消息类的新项目。

```csharp
public string AddFile(string fileName, string messageClass)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 要添加的文件路径。 |
| messageClass | 字符串 | 新项的消息类。 |

### 返回值

新项的条目 ID。

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |
| ArgumentNullException | *fileName* 为 `null` 或为空。 |
| InvalidOperationException | PST 仅以只读方式打开。 |

### 另请参见

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


