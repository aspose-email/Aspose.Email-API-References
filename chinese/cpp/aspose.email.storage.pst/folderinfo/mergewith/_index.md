---
title: "Aspose::Email::Storage::Pst::FolderInfo::MergeWith 方法"
linktitle: "MergeWith"
articleTitle: "MergeWith"
second_title: "Aspose.Email for C++"
description: "将文件夹与另一个 pst 中的文件夹合并。"
type: docs
weight: 340
url: /zh/cpp/aspose.email.storage.pst/folderinfo/mergewith/
---

## MergeWith (1 of 2) {#mergewith_1}

将文件夹与另一个 pst 中的文件夹合并。

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
MergeWith(System::SharedPtr < FolderInfo > sourceFolder)
```

| 参数 | 描述 |
| --- | --- |
| sourceFolder | 源文件夹。 |

---

## MergeWith (2 of 2) {#mergewith_2}

将该文件夹与另一个 pst 中的文件夹合并。OnItemMoved 事件将在消息和目录上均被调用。

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
MergeWith(System::SharedPtr < FolderInfo > sourceFolder, bool recursiveHandler)
```

| 参数 | 描述 |
| --- | --- |
| sourceFolder | 源文件夹。 |
| recursiveHandler | 如果为 true，OnItemMoved 将在所有消息上调用，包括子目录中的消息；否则，OnItemMoved 仅在当前目录中的消息上调用。 |

