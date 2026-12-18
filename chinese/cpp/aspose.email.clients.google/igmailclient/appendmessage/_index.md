---
title: "Aspose::Email::Clients::Google::IGmailClient::AppendMessage 方法"
linktitle: "AppendMessage"
articleTitle: "AppendMessage"
second_title: "Aspose.Email for C++"
description: "直接将消息追加到 INBOX，类似于 IMAP APPEND，绕过大多数扫描和分类。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.google/igmailclient/appendmessage/
---

## AppendMessage (1 of 2) {#appendmessage_1}

直接将消息追加到 INBOX，类似于 IMAP APPEND，绕过大多数扫描和分类。不会发送消息。

**Returns:** The Id of appended message.

```cpp
AppendMessage(System::SharedPtr < MailMessage > msg)
```

| 参数 | 描述 |
| --- | --- |
| msg | 将被追加的 MailMerssage。 |

---

## AppendMessage (2 of 2) {#appendmessage_2}

直接将消息追加到仅此用户的邮箱中，类似于 IMAP APPEND，绕过大多数扫描和分类。不会发送消息。

**Returns:** The Id of appended message.

```cpp
AppendMessage(System::SharedPtr < MailMessage > msg, System::String labelName)
```

| 参数 | 描述 |
| --- | --- |
| msg | 将被追加的 MailMerssage。 |
| labelName | 将应用于追加消息的标签名称。如果名称为 null 或为空，则会应用标签 INBOX。 |

