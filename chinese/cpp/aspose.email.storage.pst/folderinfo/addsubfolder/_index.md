---
title: "Aspose::Email::Storage::Pst::FolderInfo::AddSubFolder 方法"
linktitle: "AddSubFolder"
articleTitle: "AddSubFolder"
second_title: "Aspose.Email for C++"
description: "添加新的子文件夹。"
type: docs
weight: 50
url: /zh/cpp/aspose.email.storage.pst/folderinfo/addsubfolder/
---

## AddSubFolder (1 of 4) {#addsubfolder_1}

添加新的子文件夹。

**Returns:** The new sub-folder.

```cpp
AddSubFolder(System::String name)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 子文件夹的名称。 |

---

## AddSubFolder (2 of 4) {#addsubfolder_2}

添加新的子文件夹。

**Returns:** The new sub-folder.

```cpp
AddSubFolder(System::String name, bool createHierarchy)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 子文件夹的名称。 |
| createHierarchy | 如果设置为 true，则可以使用字符串表示法创建文件夹层次结构。反斜杠 ('\\') 用作路径分隔符。 |

---

## AddSubFolder (3 of 4) {#addsubfolder_3}

使用提供的创建选项，将具有指定名称的子文件夹添加到当前文件夹。

**Returns:** The FolderInfo representing the added subfolder.

```cpp
AddSubFolder(System::String name, System::SharedPtr < FolderCreationOptions > creationOptions)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 要添加的子文件夹的名称。 |
| creationOptions | 创建子文件夹的选项。 |

---

## AddSubFolder (4 of 4) {#addsubfolder_4}

添加新的子文件夹。

**Returns:** The new subfolder.

```cpp
AddSubFolder(System::String name, System::String containerClass)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 子文件夹的名称。 |
| containerClass | 子文件夹对象的容器类。 |

