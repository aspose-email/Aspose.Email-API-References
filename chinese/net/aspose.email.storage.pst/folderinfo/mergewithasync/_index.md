---
title: "FolderInfo.MergeWithAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FolderInfo 方法。异步地将另一个 PST 中的文件夹合并到此文件夹"
type: docs
weight: 330
url: /zh/net/aspose.email.storage.pst/folderinfo/mergewithasync/
---
## MergeWithAsync(FolderInfo, CancellationToken) {#mergewithasync_1}

异步将另一个 PST 中的文件夹合并到此文件夹。

```csharp
public Task MergeWithAsync(FolderInfo sourceFolder, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceFolder | FolderInfo | 要合并的文件夹。它必须属于另一个 PST。 |
| 令牌 | CancellationToken | 用于取消操作的令牌。 |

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

## MergeWithAsync(FolderInfo, bool, CancellationToken) {#mergewithasync}

异步将另一个 PST 中的文件夹合并到此文件夹，并为合并的消息和文件夹触发 `ItemMoved`。

```csharp
public Task MergeWithAsync(FolderInfo sourceFolder, bool recursiveHandler, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceFolder | FolderInfo | 要合并的文件夹。它必须属于另一个 PST。 |
| 令牌 | 布尔 | 用于取消操作的令牌。 |
| recursiveHandler | CancellationToken | `true` 表示同时为 *sourceFolder* 的子文件夹中的消息触发 `ItemMoved`；`false` 表示仅为直接位于 *sourceFolder* 中的消息触发。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | *sourceFolder* 属于同一个 PST。 |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |

### 另请参见

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


