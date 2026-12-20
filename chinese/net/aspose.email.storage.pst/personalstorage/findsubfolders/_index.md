---
title: "PersonalStorage.FindSubfolders"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。查找文件夹的子文件夹的条目 ID。当 FolderInfo.GetSubFolders 和 FolderInfo.EnumerateFolders 抛出异常时，可使用它读取损坏的 PST。"
type: docs
weight: 270
url: /zh/net/aspose.email.storage.pst/personalstorage/findsubfolders/
---
## PersonalStorage.FindSubfolders method

查找文件夹的子文件夹的条目 ID。当 `FolderInfo.GetSubFolders` 和 `FolderInfo.EnumerateFolders` 抛出异常时，可使用它读取损坏的 PST。

```csharp
public IList<string> FindSubfolders(string parentEntryId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentEntryId | 字符串 | 文件夹的条目 ID。 |

### 返回值

子文件夹的条目 ID。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *parentEntryId* 为 `null` 或为空。 |

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


