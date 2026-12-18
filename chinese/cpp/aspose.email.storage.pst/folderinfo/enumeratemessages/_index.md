---
title: "Aspose::Email::Storage::Pst::FolderInfo::EnumerateMessages 方法"
linktitle: "EnumerateMessages"
articleTitle: "EnumerateMessages"
second_title: "Aspose.Email for C++"
description: "从文件夹检索 MessageInfo 对象。"
type: docs
weight: 160
url: /zh/cpp/aspose.email.storage.pst/folderinfo/enumeratemessages/
---

## EnumerateMessages (1 of 4) {#enumeratemessages_1}

从文件夹检索 MessageInfo 对象。

**Returns:** An enumerable collection of all MessageInfo objects in the folder, excluding folder associated information (FAI) items.

```cpp
EnumerateMessages()
```

---

## EnumerateMessages (2 of 4) {#enumeratemessages_2}

检索从特定索引开始并限制为指定数量的 MessageInfo 对象集合。

**Returns:** An enumerable collection of MessageInfo objects starting at the specified index.

```cpp
EnumerateMessages(int32_t startIndex, int32_t count)
```

| 参数 | 描述 |
| --- | --- |
| startIndex | 要检索的第一条消息的零基索引。 |
| 计数 | 要检索的最大消息数。如果设置为 -1，则检索从指定 startIndex 开始的所有消息。 |

---

## EnumerateMessages (3 of 4) {#enumeratemessages_3}

检索指定类型的 MessageInfo 对象集合。

**Returns:** An enumerable collection of MessageInfo objects of the specified kind.

```cpp
EnumerateMessages(MessageKind kind)
```

| 参数 | 描述 |
| --- | --- |
| kind | 要检索的项目类型，例如普通消息或文件夹关联信息项。 |

---

## EnumerateMessages (4 of 4) {#enumeratemessages_4}

检索与指定查询匹配的 MessageInfo 对象集合。

**Returns:** An enumerable collection of MessageInfo objects matching the query.

```cpp
EnumerateMessages(System::SharedPtr < Tools::Search::MailQuery > mailQuery)
```

| 参数 | 描述 |
| --- | --- |
| mailQuery | 用于过滤邮件的查询条件。 |

