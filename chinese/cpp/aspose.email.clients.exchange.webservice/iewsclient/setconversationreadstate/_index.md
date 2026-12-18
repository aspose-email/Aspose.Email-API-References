---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::SetConversationReadState 方法"
linktitle: "SetConversationReadState"
articleTitle: "SetConversationReadState"
second_title: "Aspose.Email for C++"
description: "将对话项的已读状态设置为指定值"
type: docs
weight: 1470
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/setconversationreadstate/
---

## SetConversationReadState (1 of 2) {#setconversationreadstate_1}

将对话项的已读状态设置为指定值

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
SetConversationReadState(System::String conversationId, bool isRead)
```

| 参数 | 描述 |
| --- | --- |
| conversationId | 要更改的会话 Id |
| isRead | 一个标志，用于在对话中设置项目的已读状态。 |

---

## SetConversationReadState (2 of 2) {#setconversationreadstate_2}

将位于指定文件夹中的对话项目的已读状态设置为指定的值

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
SetConversationReadState(System::String conversationId, System::String contextFolderId, bool isRead)
```

| 参数 | 描述 |
| --- | --- |
| conversationId | 要更改的会话 Id |
| contextFolderId | 会话项所在的文件夹 Id。注意：如果设置为 null（或空），所有会话项将被复制 |
| isRead | 一个标志，用于在对话中设置项目的已读状态。 |

