---
title: "Aspose::Email::Storage::Mbox::MboxStorageReader::EnumerateMessages 方法"
linktitle: "EnumerateMessages"
articleTitle: "EnumerateMessages"
second_title: "Aspose.Email for C++"
description: "公开枚举器，支持对存储中消息的迭代。"
type: docs
weight: 70
url: /zh/cpp/aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/
---

## EnumerateMessages (1 of 6) {#enumeratemessages_1}

公开枚举器，支持对存储中消息的迭代。

**Returns:** System::Collections::Generic::IEnumerable<T> , that represents an enumerator that iterates through a messages in storage.

```cpp
EnumerateMessages()
```

---

## EnumerateMessages (2 of 6) {#enumeratemessages_2}

枚举指定数量的邮件消息，从给定的索引开始。

**Returns:** An enumerable collection of MailMessage instances starting from the specified index. The collection may be empty if there are no messages in the specified range.

```cpp
EnumerateMessages(int32_t startIndex, int32_t count)
```

| 参数 | 描述 |
| --- | --- |
| startIndex | 要检索的第一条消息的零基索引。如果 startIndex 大于或等于项目总数，则会抛出 ArgumentOutOfRangeException。 |
| 计数 | 要检索的最大消息数。如果设置为 -1，则会读取从起始索引开始的所有消息。 |

---

## EnumerateMessages (3 of 6) {#enumeratemessages_3}

公开枚举器，支持对存储中消息的迭代。

**Returns:** System::Collections::Generic::IEnumerable<T> , that represents an enumerator that iterates through a messages in storage.

```cpp
EnumerateMessages(System::SharedPtr < EmlLoadOptions > options)
```

| 参数 | 描述 |
| --- | --- |
| 选项 | 在从 Mbox 存储读取消息时指定 EmlLoadOptions。 |

---

## EnumerateMessages (4 of 6) {#enumeratemessages_4}

使用提供的加载选项，枚举指定数量的邮件消息，从给定的索引开始。

**Returns:** An enumerable collection of MailMessage instances starting from the specified index. The collection may be empty if there are no messages in the specified range.

```cpp
EnumerateMessages(System::SharedPtr < EmlLoadOptions > options, int32_t startIndex, int32_t count)
```

| 参数 | 描述 |
| --- | --- |
| 选项 | 指定如何加载 EML 文件的 EmlLoadOptions。 |
| startIndex | 要检索的第一条消息的零基索引。如果 startIndex 大于或等于项目总数，则会抛出 ArgumentOutOfRangeException。 |
| 计数 | 要检索的最大消息数。如果设置为 -1，则会读取从起始索引开始的所有消息。 |

---

## EnumerateMessages (5 of 6) {#enumeratemessages_5}

使用提供的加载选项，枚举匹配指定查询的邮件消息。

**Returns:** An enumerable collection of MailMessage instances that match the specified query. The collection may be empty if no messages match.

```cpp
EnumerateMessages(System::SharedPtr < EmlLoadOptions > options, System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 选项 | 指定如何读取 EML 的 EmlLoadOptions。 |
| 查询 | 用于过滤消息的 MailQuery。 |

---

## EnumerateMessages (6 of 6) {#enumeratemessages_6}

枚举匹配指定查询的邮件消息。

**Returns:** An enumerable collection of MailMessage instances that match the specified query. The collection may be empty if no messages match.

```cpp
EnumerateMessages(System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | 用于过滤消息的 MailQuery。 |

