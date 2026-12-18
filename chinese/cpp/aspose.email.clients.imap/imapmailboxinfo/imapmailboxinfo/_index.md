---
title: "Aspose::Email::Clients::Imap::ImapMailboxInfo::ImapMailboxInfo 构造函数"
linktitle: "ImapMailboxInfo"
articleTitle: "ImapMailboxInfo"
second_title: "Aspose.Email for C++"
description: "初始化 ImapMailboxInfo 类的新实例。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.imap/imapmailboxinfo/imapmailboxinfo/
---

## ImapMailboxInfo {#imapmailboxinfo}

初始化 ImapMailboxInfo 类的新实例。

**Returns:** Aspose::Email::Clients::Imap::

```cpp
ImapMailboxInfo(System::SharedPtr < ImapFolderInfo > allMessages, System::SharedPtr < ImapFolderInfo > archivedMessages, System::SharedPtr < ImapFolderInfo > draftMessages, System::SharedPtr < ImapFolderInfo > flaggedMessages, System::SharedPtr < ImapFolderInfo > junkMessages, System::SharedPtr < ImapFolderInfo > sentMessages, System::SharedPtr < ImapFolderInfo > trash, System::SharedPtr < ImapFolderInfo > important, System::SharedPtr < ImapFolderInfo > inbox)
```

| 参数 | 描述 |
| --- | --- |
| allMessages | 此邮箱显示用户消息存储中的所有邮件。 |
| archivedMessages | 此邮箱用于归档邮件。 |
| draftMessages | 此邮箱用于保存草稿邮件，通常是正在撰写但尚未发送的邮件。 |
| flaggedMessages | 此邮箱显示所有以某种方式标记为“重要”的邮件。 |
| junkMessages | 此邮箱用于存放被视为垃圾邮件的邮件。 |
| sentMessages | 此邮箱用于保存已发送邮件的副本。 |
| trash | 此邮箱用于保存已删除或标记为删除的邮件。 |
| important | 此邮箱用于保存已标记为重要的邮件。 |
| inbox | 此邮箱用于保存收到的邮件。 |

