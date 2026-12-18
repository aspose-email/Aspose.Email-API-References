---
title: "Aspose::Email::Clients::Graph::IGraphClient::CreateMessage 方法"
linktitle: "CreateMessage"
articleTitle: "CreateMessage"
second_title: "Aspose.Email for C++"
description: "在指定文件夹中创建邮件"
type: docs
weight: 90
url: /zh/cpp/aspose.email.clients.graph/igraphclient/createmessage/
---

## CreateMessage (1 of 2) {#createmessage_1}

在指定文件夹中创建邮件

**Returns:** virtual System::SharedPtr < MailMessage > Aspose::Email::Clients::Graph::

```cpp
CreateMessage(System::String folderId, System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| folderId | 父文件夹 ID |
| 消息 | 待创建的 MailMessage |

---

## CreateMessage (2 of 2) {#createmessage_2}

在指定文件夹中创建邮件

**Returns:** Created message

```cpp
CreateMessage(System::String folderId, System::SharedPtr < Mapi::MapiMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| folderId | 父文件夹 ID |
| 消息 | 待创建的 Mapi 消息 |

