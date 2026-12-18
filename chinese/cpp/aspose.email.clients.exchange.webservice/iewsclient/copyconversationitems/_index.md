---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::CopyConversationItems 方法"
linktitle: "CopyConversationItems"
articleTitle: "CopyConversationItems"
second_title: "Aspose.Email for C++"
description: "将位于指定文件夹中的会话项目复制到指定的目标文件夹。"
type: docs
weight: 100
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/copyconversationitems/
---

## CopyConversationItems (1 of 2) {#copyconversationitems_1}

将位于指定文件夹中的会话项目复制到指定的目标文件夹。

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
CopyConversationItems(System::String conversationId, System::String contextFolderId, System::String destinationFolderId)
```

| 参数 | 描述 |
| --- | --- |
| conversationId | 要复制的会话的 Id |
| contextFolderId | 会话项所在的文件夹 Id。注意：如果设置为 null（或空），所有会话项将被复制 |
| destinationFolderId | 要复制项目的目标文件夹 Id |

---

## CopyConversationItems (2 of 2) {#copyconversationitems_2}

将会话项复制到指定的目标文件夹

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
CopyConversationItems(System::String conversationId, System::String destinationFolderId)
```

| 参数 | 描述 |
| --- | --- |
| conversationId | 要复制的会话的 Id |
| destinationFolderId | 要复制项目的目标文件夹 Id |

