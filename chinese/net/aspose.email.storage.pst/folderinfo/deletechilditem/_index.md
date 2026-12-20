---
title: "FolderInfo.DeleteChildItem"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FolderInfo 方法。通过其条目 ID 删除此文件夹的消息或子文件夹"
type: docs
weight: 210
url: /zh/net/aspose.email.storage.pst/folderinfo/deletechilditem/
---
## FolderInfo.DeleteChildItem method

根据其条目 ID 删除此文件夹的邮件或子文件夹。

```csharp
public void DeleteChildItem(byte[] entryId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | Byte[] | 要删除的项的 entry ID。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *entryId* 为 `null`。 |
| InvalidOperationException | 该项不属于此文件夹或无法删除，或 *entryId* 无效。 |
| InvalidOperationException | PST 仅以只读方式打开。 |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |

## 备注

该项必须是此文件夹的直接子项。

### 另请参见

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


