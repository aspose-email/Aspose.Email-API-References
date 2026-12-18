---
title: "Aspose::Email::Storage::Pst::PersonalStorage::GetParentFolder 方法"
linktitle: "GetParentFolder"
articleTitle: "GetParentFolder"
second_title: "Aspose.Email for C++"
description: "获取消息的父文件夹。"
type: docs
weight: 280
url: /zh/cpp/aspose.email.storage.pst/personalstorage/getparentfolder/
---

## GetParentFolder (1 of 2) {#getparentfolder_1}

获取消息的父文件夹。

**Returns:** The parent folder FolderInfo of message.

```cpp
GetParentFolder(System::ArrayPtr< uint8_t > entryId)
```

| 参数 | 描述 |
| --- | --- |
| entryId | 消息或文件夹的条目 ID。 |

---

## GetParentFolder (2 of 2) {#getparentfolder_2}

查找并枚举所有软删除的项目。

**Returns:** An enumerable collection of RestoredItemEntry objects, each containing a soft-deleted message and the folder Id it was originally located in.

```cpp
GetParentFolder(System::String entryIdString)
```

| 参数 | 描述 |
| --- | --- |
| entryIdString | 消息或文件夹的条目 ID 的字符串表示。 |

