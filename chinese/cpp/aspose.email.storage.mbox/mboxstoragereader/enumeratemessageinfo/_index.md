---
title: "Aspose::Email::Storage::Mbox::MboxStorageReader::EnumerateMessageInfo 方法"
linktitle: "EnumerateMessageInfo"
articleTitle: "EnumerateMessageInfo"
second_title: "Aspose.Email for C++"
description: "公开枚举器，支持对存储中消息的迭代。"
type: docs
weight: 60
url: /zh/cpp/aspose.email.storage.mbox/mboxstoragereader/enumeratemessageinfo/
---

## EnumerateMessageInfo (1 of 3) {#enumeratemessageinfo_1}

公开枚举器，支持对存储中消息的迭代。

**Returns:** System::Collections::Generic::IEnumerable<T> , that represents an enumerator that iterates through a messages in storage.

```cpp
EnumerateMessageInfo()
```

---

## EnumerateMessageInfo (2 of 3) {#enumeratemessageinfo_2}

枚举指定数量的邮件信息条目，从给定的索引开始。

**Returns:** An enumerable collection of MboxMessageInfo instances starting from the specified index. The collection may be empty if there are no messages in the specified range.

```cpp
EnumerateMessageInfo(int32_t startIndex, int32_t count)
```

| 参数 | 描述 |
| --- | --- |
| startIndex | 要检索的第一条消息的零基索引。如果 startIndex 大于或等于项目总数，则会抛出 ArgumentOutOfRangeException。 |
| 计数 | 要检索的邮件信息条目的最大数量。如果设置为 -1，将读取从起始索引开始的所有邮件。 |

---

## EnumerateMessageInfo (3 of 3) {#enumeratemessageinfo_3}

枚举与指定查询匹配的邮件信息。

**Returns:** An enumerable collection of MboxMessageInfo instances that match the specified query. The collection may be empty if no messages match.

```cpp
EnumerateMessageInfo(System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | 用于过滤消息的 MailQuery。 |

