---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::DeleteConversationItems method"
linktitle: "DeleteConversationItems"
articleTitle: "DeleteConversationItems"
second_title: "Aspose.Email for C++"
description: "删除指定会话的所有项目"
type: docs
weight: 240
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/deleteconversationitems/
---

## DeleteConversationItems (1 of 2) {#deleteconversationitems_1}

删除指定会话的所有项目

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
DeleteConversationItems(System::String conversationId)
```

| 参数 | 描述 |
| --- | --- |
| conversationId | 要删除的会话 Id |

---

## DeleteConversationItems (2 of 2) {#deleteconversationitems_2}

删除位于指定文件夹中的会话项。

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
DeleteConversationItems(System::String conversationId, System::String contextFolderId)
```

| 参数 | 描述 |
| --- | --- |
| conversationId | 要删除的会话 Id |
| contextFolderId | 要删除会话项的文件夹 Id。注意：如果设置为 null（或为空），所有会话项将被删除。 |

