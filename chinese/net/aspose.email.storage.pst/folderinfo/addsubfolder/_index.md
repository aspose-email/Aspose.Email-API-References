---
title: "FolderInfo.AddSubFolder"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FolderInfo 方法。添加子文件夹。使用 createHierarchy 时，名称可以是路径，缺失的文件夹将被创建"
type: docs
weight: 170
url: /zh/net/aspose.email.storage.pst/folderinfo/addsubfolder/
---
## AddSubFolder(string, bool) {#addsubfolder_2}

添加子文件夹。使用 *createHierarchy* 时，名称可以是路径，缺失的文件夹将被创建。

```csharp
public FolderInfo AddSubFolder(string name, bool createHierarchy)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 子文件夹的名称，或者在 *createHierarchy* 为 `true` 时的路径，例如 `Parent\Child`。 |
| createHierarchy | 布尔 | `true` 表示将 *name* 视为由反斜杠分隔的路径，并创建尚不存在的文件夹。 |

### 返回值

新的子文件夹。

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |
| ArgumentNullException | *name* 为 `null` 或为空。 |
| InvalidOperationException | PST 仅以只读方式打开。 |

## 备注

新文件夹继承此文件夹的容器类，如果此文件夹没有，则为 `IPF.Note`。

### 另请参见

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## AddSubFolder(string) {#addsubfolder}

使用指定名称添加子文件夹。

```csharp
public FolderInfo AddSubFolder(string name)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 子文件夹的名称。 |

### 返回值

新的子文件夹。

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |
| ArgumentNullException | *name* 为 `null` 或为空。 |
| InvalidOperationException | PST 仅以只读方式打开。 |
| InvalidOperationException | 已存在同名子文件夹。名称比较时不区分大小写。 |

## 备注

新文件夹继承此文件夹的容器类，如果此文件夹没有，则为 `IPF.Note`。

### 另请参见

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## AddSubFolder(string, string) {#addsubfolder_3}

添加具有指定名称和容器类的子文件夹。

```csharp
public FolderInfo AddSubFolder(string name, string containerClass)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 子文件夹的名称。 |
| containerClass | 字符串 | 新文件夹的容器类，例如邮件使用 `IPF.Note`，日历使用 `IPF.Appointment`。 |

### 返回值

新的子文件夹。

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | PST 为 ANSI 格式，无法编辑。 |
| ArgumentNullException | *name* 为 `null` 或为空。 |
| InvalidOperationException | PST 仅以只读方式打开。 |
| InvalidOperationException | 已存在同名子文件夹。名称比较时不区分大小写。 |

### 另请参见

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## AddSubFolder(string, FolderCreationOptions) {#addsubfolder_1}

使用提供的创建选项，将具有指定名称的子文件夹添加到当前文件夹。

```csharp
public FolderInfo AddSubFolder(string name, FolderCreationOptions creationOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 要添加的子文件夹名称。 |
| creationOptions | FolderCreationOptions | 创建子文件夹的选项。 |

### 返回值

表示已添加子文件夹的 [`FolderInfo`](../)

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | throws，如果 PST 文件版本为 ANSI。 |
| ArgumentNullException | throws，如果子文件夹名称为 null 或为空。 |
| InvalidOperationException | 抛出异常，如果 PST 只以只读方式打开。 |
| InvalidOperationException | 抛出异常，如果已存在同名文件夹。文件夹是否可以同名取决于 [`AllowNameCaseDifference`](../../foldercreationoptions/allownamecasedifference/) 参数。 |

## 备注

*name* can be a path with backslash separators, such as `Parent1\Parent2\Subfolder`; set `FolderCreationOptions.CreateHierarchy` to create the parent folders that do not exist yet. Whether a folder with the same name already exists depends on `FolderCreationOptions.AllowNameCaseDifference`: when it is `false` (the default), names are compared case-insensitively and an existing name throws `InvalidOperationException`; when it is `true`, a name that differs only in case creates a new folder.

## 示例

此示例创建一个三层深的文件夹，并添加缺失的父文件夹。

[C#]

```csharp
using (var pst = PersonalStorage.FromFile("archive.pst"))
{
    // 将名称视为路径并创建尚不存在的文件夹
    var options = new FolderCreationOptions { CreateHierarchy = true };

    var folder = pst.RootFolder.AddSubFolder(@"Projects\2026\Reports", options);
    Console.WriteLine($"Created {folder.DisplayName}");
}
```

[Visual Basic]

```csharp
Using pst As PersonalStorage = PersonalStorage.FromFile("archive.pst")
    ' Treat the name as a path and create the folders that do not exist yet
    Dim options As New FolderCreationOptions With {.CreateHierarchy = True}

    Dim folder As FolderInfo = pst.RootFolder.AddSubFolder("Projects\2026\Reports", options)
    Console.WriteLine($"Created {folder.DisplayName}")
End Using
```

### 另请参见

* class [FolderCreationOptions](../../foldercreationoptions/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


