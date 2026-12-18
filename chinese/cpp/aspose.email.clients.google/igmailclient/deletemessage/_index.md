---
title: "Aspose::Email::Clients::Google::IGmailClient::DeleteMessage 方法"
linktitle: "DeleteMessage"
articleTitle: "DeleteMessage"
second_title: "Aspose.Email for C++"
description: "立即并永久删除指定的消息。"
type: docs
weight: 150
url: /zh/cpp/aspose.email.clients.google/igmailclient/deletemessage/
---

## DeleteMessage (1 of 2) {#deletemessage_1}

立即且永久删除指定的消息。此操作无法撤销。建议使用带参数 moveToTrash 的 DeleteMessage 方法进行覆盖。

**Returns:** virtual void Aspose::Email::Clients::Google::

```cpp
DeleteMessage(System::String id)
```

| 参数 | 描述 |
| --- | --- |
| id | 要删除的消息的 ID。 |

---

## DeleteMessage (2 of 2) {#deletemessage_2}

如果 moveToTrash 为 true，则将指定的消息移动到垃圾箱；如果为 false，则永久删除。

**Returns:** virtual void Aspose::Email::Clients::Google::

```cpp
DeleteMessage(System::String id, bool moveToTrash)
```

| 参数 | 描述 |
| --- | --- |
| id | 要移动到垃圾箱或删除的消息的 ID。 |
| moveToTrash | 如果为 true，则将指定的消息移动到垃圾箱；如果为 false，则永久删除。 |

