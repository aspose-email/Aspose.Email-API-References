---
title: "PersonalStorage.MoveItem"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。将消息移动到同一 PST 的另一个文件夹。"
type: docs
weight: 350
url: /zh/net/aspose.email.storage.pst/personalstorage/moveitem/
---
## MoveItem(MessageInfo, FolderInfo) {#moveitem_1}

将邮件移动到同一 PST 中的另一个文件夹。

```csharp
public void MoveItem(MessageInfo message, FolderInfo newFolder)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MessageInfo | 要移动的消息。 |
| newFolder | FolderInfo | 要将消息移动到的文件夹。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *message* 为 `null`。 |
| ArgumentNullException | *newFolder* 为 `null`。 |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |

### 另请参见

* class [MessageInfo](../../messageinfo/)
* class [FolderInfo](../../folderinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## MoveItem(FolderInfo, FolderInfo) {#moveitem}

将文件夹移动到同一 PST 中的另一个父文件夹。

```csharp
public void MoveItem(FolderInfo folder, FolderInfo newFolder)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | FolderInfo | 要移动的文件夹。 |
| newFolder | FolderInfo | 新的父文件夹。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *folder* 为 `null`。 |
| ArgumentNullException | *newFolder* 为 `null`。 |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |
| InvalidOperationException | *folder* 是根文件夹，无法移动。 |
| InvalidOperationException | *newFolder* 是 *folder* 本身。 |
| InvalidOperationException | *newFolder* 是 *folder* 的子文件夹。 |

### 另请参见

* class [FolderInfo](../../folderinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


