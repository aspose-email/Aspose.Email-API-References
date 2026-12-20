---
title: "PersonalStorage.CreatePredefinedFolder"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。创建一个标准的 Outlook 文件夹（如收件箱或日历），使用指定的名称。"
type: docs
weight: 160
url: /zh/net/aspose.email.storage.pst/personalstorage/createpredefinedfolder/
---
## CreatePredefinedFolder(string, StandardIpmFolder, bool) {#createpredefinedfolder_1}

使用指定的名称创建标准 Outlook 文件夹，例如收件箱或日历。

```csharp
public FolderInfo CreatePredefinedFolder(string name, StandardIpmFolder defaultFolder, 
    bool createHierarchy)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 文件夹的名称。 |
| defaultFolder | StandardIpmFolder | 要创建的标准文件夹。 |
| createHierarchy | 布尔 | `true` 表示将 *name* 视为由反斜杠分隔的路径，并创建尚不存在的文件夹。 |

### 返回值

新文件夹。

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |

### 另请参见

* class [FolderInfo](../../folderinfo/)
* enum [StandardIpmFolder](../../standardipmfolder/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## CreatePredefinedFolder(string, StandardIpmFolder) {#createpredefinedfolder}

使用指定的名称创建标准 Outlook 文件夹，例如收件箱或日历。

```csharp
public FolderInfo CreatePredefinedFolder(string name, StandardIpmFolder defaultFolder)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 文件夹的名称。 |
| defaultFolder | StandardIpmFolder | 要创建的标准文件夹。 |

### 返回值

新文件夹。

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | PST 仅以只读方式打开。 |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |
| InvalidOperationException | 此标准文件夹已在 PST 中存在。 |
| NotImplementedException | 该文件是 OST。 |

### 另请参见

* class [FolderInfo](../../folderinfo/)
* enum [StandardIpmFolder](../../standardipmfolder/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


