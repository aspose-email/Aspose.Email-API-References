---
title: "Aspose::Email::Clients::Graph::IGraphClient::CreateMessage метод"
linktitle: "CreateMessage"
articleTitle: "CreateMessage"
second_title: "Aspose.Email for C++"
description: "Создает сообщение в указанной папке"
type: docs
weight: 90
url: /ru/cpp/aspose.email.clients.graph/igraphclient/createmessage/
---

## CreateMessage (1 of 2) {#createmessage_1}

Создает сообщение в указанной папке

**Returns:** virtual System::SharedPtr < MailMessage > Aspose::Email::Clients::Graph::

```cpp
CreateMessage(System::String folderId, System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| folderId | Идентификатор родительской папки |
| сообщение | MailMessage для создания |

---

## CreateMessage (2 of 2) {#createmessage_2}

Создает сообщение в указанной папке

**Returns:** Created message

```cpp
CreateMessage(System::String folderId, System::SharedPtr < Mapi::MapiMessage > message)
```

| Параметр | Описание |
| --- | --- |
| folderId | Идентификатор родительской папки |
| сообщение | Mapi сообщение для создания |

