---
title: "FolderInfo.DeleteChildItems"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FolderInfo 方法。删除文件夹中指定的消息。"
type: docs
weight: 220
url: /zh/net/aspose.email.storage.pst/folderinfo/deletechilditems/
---
## FolderInfo.DeleteChildItems method

删除文件夹中指定的邮件。

```csharp
public void DeleteChildItems(IEnumerable<string> entryIdCollection)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryIdCollection | IEnumerable`1 | 要删除的消息的条目 ID。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | PST 仅以只读方式打开。 |
| InvalidOperationException | 某个项目不属于此文件夹或无法删除，例如搜索文件夹或已删除邮件文件夹，或条目 ID 无效。 |
| ArgumentNullException | *entryIdCollection* 为 `null`。 |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |

### 另请参见

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


