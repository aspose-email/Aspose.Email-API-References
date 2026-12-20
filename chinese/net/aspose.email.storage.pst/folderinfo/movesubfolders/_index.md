---
title: "FolderInfo.MoveSubfolders"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FolderInfo 方法。将此文件夹的所有子文件夹移动到另一个父文件夹。"
type: docs
weight: 350
url: /zh/net/aspose.email.storage.pst/folderinfo/movesubfolders/
---
## FolderInfo.MoveSubfolders method

将此文件夹的所有子文件夹移动到另一个父文件夹。

```csharp
public void MoveSubfolders(FolderInfo newFolder)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| newFolder | FolderInfo | 新的父文件夹。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |
| ArgumentNullException | *newFolder* 为 `null`。 |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *newFolder* 未从 [`PersonalStorage`](../../personalstorage/) 获取。 |
| InvalidOperationException | *newFolder* 是此文件夹的子文件夹。 |

### 另请参见

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


