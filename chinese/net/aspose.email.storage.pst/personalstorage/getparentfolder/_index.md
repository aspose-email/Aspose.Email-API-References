---
title: "PersonalStorage.GetParentFolder"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。获取包含消息或文件夹的父文件夹。"
type: docs
weight: 300
url: /zh/net/aspose.email.storage.pst/personalstorage/getparentfolder/
---
## GetParentFolder(string) {#getparentfolder_1}

获取包含邮件或文件夹的文件夹。

```csharp
public FolderInfo GetParentFolder(string entryIdString)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryIdString | 字符串 | 消息或文件夹的条目 ID，作为字符串。 |

### 返回值

父文件夹。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *entryIdString* 为 `null` 或为空。 |

### 另请参见

* class [FolderInfo](../../folderinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## GetParentFolder(byte[]) {#getparentfolder}

获取包含邮件或文件夹的文件夹。

```csharp
public FolderInfo GetParentFolder(byte[] entryId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | Byte[] | 消息或文件夹的条目 ID。 |

### 返回值

父文件夹。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *entryId* 为 `null`。 |
| InvalidOperationException | *entryId* 标识根文件夹，该文件夹没有父级。 |

### 另请参见

* class [FolderInfo](../../folderinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


