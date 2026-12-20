---
title: "FolderInfo.MergeWith"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FolderInfo 方法。将另一个 PST 中的文件夹合并到此文件夹"
type: docs
weight: 320
url: /zh/net/aspose.email.storage.pst/folderinfo/mergewith/
---
## MergeWith(FolderInfo) {#mergewith}

将另一个 PST 中的文件夹合并到此文件夹。

```csharp
public void MergeWith(FolderInfo sourceFolder)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceFolder | FolderInfo | 要合并的文件夹。它必须属于另一个 PST。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | *sourceFolder* 属于同一个 PST。 |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |

### 另请参见

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## MergeWith(FolderInfo, bool) {#mergewith_1}

将另一个 PST 中的文件夹合并到此文件夹，并为合并的消息和文件夹触发 `ItemMoved`。

```csharp
public void MergeWith(FolderInfo sourceFolder, bool recursiveHandler)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceFolder | FolderInfo | 要合并的文件夹。它必须属于另一个 PST。 |
| recursiveHandler | 布尔 | `true` 表示同时为 *sourceFolder* 的子文件夹中的消息触发 `ItemMoved`；`false` 表示仅为直接位于 *sourceFolder* 中的消息触发。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | *sourceFolder* 属于同一个 PST。 |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |

### 另请参见

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


