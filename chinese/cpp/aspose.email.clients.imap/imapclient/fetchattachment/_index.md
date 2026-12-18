---
title: "Aspose::Email::Clients::Imap::ImapClient::FetchAttachment method"
linktitle: "FetchAttachment"
articleTitle: "FetchAttachment"
second_title: "Aspose.Email for C++"
description: "获取指定的附件"
type: docs
weight: 1110
url: /zh/cpp/aspose.email.clients.imap/imapclient/fetchattachment/
---

## FetchAttachment (1 of 2) {#fetchattachment_1}

获取指定的附件

**Returns:** Attachment that represents attachment

```cpp
FetchAttachment(int32_t sequenceNumber, System::String attachmentName)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| attachmentName | 附件的名称 |

---

## FetchAttachment (2 of 2) {#fetchattachment_2}

获取指定的附件

**Returns:** Attachment that represents attachment

```cpp
FetchAttachment(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String attachmentName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| attachmentName | 附件的名称 |

