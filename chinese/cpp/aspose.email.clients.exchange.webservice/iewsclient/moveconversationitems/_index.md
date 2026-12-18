---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::MoveConversationItems 方法"
linktitle: "MoveConversationItems"
articleTitle: "MoveConversationItems"
second_title: "Aspose.Email for C++"
description: "将位于指定文件夹中的会话项目移动到指定的目标文件夹。"
type: docs
weight: 1150
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/moveconversationitems/
---

## MoveConversationItems (1 of 2) {#moveconversationitems_1}

将位于指定文件夹中的会话项目移动到指定的目标文件夹。

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
MoveConversationItems(System::String conversationId, System::String contextFolderId, System::String destinationFolderId)
```

| 参数 | 描述 |
| --- | --- |
| conversationId | 要移动的会话的 Id |
| contextFolderId | 要从中移动会话项的文件夹 Id。注意：如果设置为 null（或空），所有会话项将被移动 |
| destinationFolderId | 要移动项目的目标文件夹 Id |

---

## MoveConversationItems (2 of 2) {#moveconversationitems_2}

将会话项移动到指定的目标文件夹

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
MoveConversationItems(System::String conversationId, System::String destinationFolderId)
```

| 参数 | 描述 |
| --- | --- |
| conversationId | 要删除的会话 Id |
| destinationFolderId | 要移动项目的目标文件夹 Id |

