---
title: "FolderInfo.GetSubFolders"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FolderInfo 方法。获取文件夹的子文件夹。"
type: docs
weight: 310
url: /zh/net/aspose.email.storage.pst/folderinfo/getsubfolders/
---
## GetSubFolders() {#getsubfolders}

获取文件夹的子文件夹。

```csharp
public FolderInfoCollection GetSubFolders()
```

### 返回值

子文件夹。

## 备注

对于子文件夹众多的文件夹，`EnumerateFolders` 会一次读取一个子文件夹。

### 另请参见

* class [FolderInfoCollection](../../folderinfocollection/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetSubFolders(FolderKind) {#getsubfolders_1}

获取指定类型的子文件夹。

```csharp
public FolderInfoCollection GetSubFolders(FolderKind kind)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 类型 | FolderKind | 返回哪种类型的文件夹：普通文件夹、搜索文件夹或两者皆返回。 |

### 返回值

子文件夹。

### 另请参见

* class [FolderInfoCollection](../../folderinfocollection/)
* enum [FolderKind](../../folderkind/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetSubFolders(MailQuery) {#getsubfolders_2}

获取匹配查询的子文件夹。

```csharp
public FolderInfoCollection GetSubFolders(MailQuery query)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | MailQuery | 使用 [`PersonalStorageQueryBuilder`](../../personalstoragequerybuilder/) 构建的搜索查询，例如使用其 `FolderName` 或 `ContentsCount` 字段。 |

### 返回值

匹配的子文件夹。

### 另请参见

* class [FolderInfoCollection](../../folderinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


