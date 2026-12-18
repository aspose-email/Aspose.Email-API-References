---
title: "Aspose::Email::Storage::Pst::FolderInfo::GetContents 方法"
linktitle: "GetContents"
articleTitle: "GetContents"
second_title: "Aspose.Email for C++"
description: "获取消息集合。"
type: docs
weight: 290
url: /zh/cpp/aspose.email.storage.pst/folderinfo/getcontents/
---

## GetContents (1 of 6) {#getcontents_1}

获取消息集合。

**Returns:** Collection of MessageInfo .

```cpp
GetContents()
```

---

## GetContents (2 of 6) {#getcontents_2}

获取消息集合。

**Returns:** Collection of MessageInfo .

```cpp
GetContents(bool tryToReadCorruptedContents)
```

| 参数 | 描述 |
| --- | --- |
| tryToReadCorruptedContents | 如果此参数的值为 true，方法将尝试读取内容，即使文件已损坏。若 GetContents() 方法因文件损坏抛出异常，可使用该值。如果此参数的值为 false，方法的行为与不带参数的 GetContents() 方法相同。 |

---

## GetContents (3 of 6) {#getcontents_3}

获取消息集合。

**Returns:** Collection of MessageInfo .

```cpp
GetContents(int32_t startIndex, int32_t count)
```

| 参数 | 描述 |
| --- | --- |
| startIndex | 起始邮件索引。 |
| 计数 | 将检索的邮件数量。 |

---

## GetContents (4 of 6) {#getcontents_4}

获取消息集合。

**Returns:** Collection of MessageInfo .

```cpp
GetContents(MessageKind kind)
```

| 参数 | 描述 |
| --- | --- |
| kind | 消息类型。 |

---

## GetContents (5 of 6) {#getcontents_5}

获取消息集合。

**Returns:** Collection of MessageInfo .

```cpp
GetContents(System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | 表示搜索查询的 MailQuery。 |

---

## GetContents (6 of 6) {#getcontents_6}

获取消息集合。

**Returns:** Collection of MessageInfo .

```cpp
GetContents(System::SharedPtr < Tools::Search::MailQuery > query, int32_t startIndex, int32_t count)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | 表示搜索查询的 MailQuery。 |
| startIndex | 起始邮件索引。 |
| 计数 | 将检索的邮件数量。 |

