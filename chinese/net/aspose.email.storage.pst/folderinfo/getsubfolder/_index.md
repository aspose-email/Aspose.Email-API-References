---
title: "FolderInfo.GetSubFolder"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FolderInfo 方法。获取具有指定名称的子文件夹"
type: docs
weight: 300
url: /zh/net/aspose.email.storage.pst/folderinfo/getsubfolder/
---
## GetSubFolder(string) {#getsubfolder}

获取具有指定名称的子文件夹。

```csharp
public FolderInfo GetSubFolder(string name)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 子文件夹的名称。比较区分大小写。 |

### 返回值

子文件夹，如果不存在具有此名称的子文件夹，则为 `null`。

### 另请参见

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetSubFolder(string, bool) {#getsubfolder_1}

获取具有指定名称的子文件夹，可选择忽略大小写。

```csharp
public FolderInfo GetSubFolder(string name, bool ignoreCase)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 子文件夹的名称。 |
| ignoreCase | 布尔 | `true` 表示不区分大小写地比较名称。 |

### 返回值

子文件夹，如果不存在具有此名称的子文件夹，则为 `null`。

### 另请参见

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetSubFolder(string, bool, bool) {#getsubfolder_2}

从当前文件夹检索具有指定名称的子文件夹。

```csharp
public FolderInfo GetSubFolder(string name, bool ignoreCase, bool handlePathSeparator)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 要检索的子文件夹名称。 |
| ignoreCase | 布尔 | 指定是否对具有给定名称的文件夹执行不区分大小写的搜索。 |
| handlePathSeparator | 布尔 | 指定如果指定的文件夹名称包含反斜杠，是否应将其视为路径。 |

### 返回值

表示检索到的子文件夹的 [`FolderInfo`](../)，如果未找到子文件夹，则为 `null`。

## 备注

*name* 参数指定要检索的子文件夹的名称。*ignoreCase* 参数决定对子文件夹名称的搜索是区分大小写还是不区分大小写。如果设置为 `true`，搜索将不区分大小写；否则，将区分大小写。*handlePathSeparator* 参数指定如果指定的文件夹名称包含反斜杠，是否应将其视为路径。如果设置为 `true`，方法将把文件夹名称解释为路径，尝试使用该路径导航到子文件夹。如果设置为 `false`，方法将把文件夹名称视为普通名称，搜索完全匹配的子文件夹。如果找到子文件夹，方法返回表示检索到的子文件夹的 [`FolderInfo`](../) 对象。如果未找到子文件夹，方法返回 `null`。

### 另请参见

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


