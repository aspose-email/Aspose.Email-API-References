---
title: "Aspose::Email::Clients::Imap::ImapClient::FetchAttachment метод"
linktitle: "FetchAttachment"
articleTitle: "FetchAttachment"
second_title: "Aspose.Email for C++"
description: "Получает указанное вложение."
type: docs
weight: 1110
url: /ru/cpp/aspose.email.clients.imap/imapclient/fetchattachment/
---

## FetchAttachment (1 of 2) {#fetchattachment_1}

Получает указанное вложение.

**Returns:** Attachment that represents attachment

```cpp
FetchAttachment(int32_t sequenceNumber, System::String attachmentName)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| attachmentName | Имя вложения |

---

## FetchAttachment (2 of 2) {#fetchattachment_2}

Получает указанное вложение.

**Returns:** Attachment that represents attachment

```cpp
FetchAttachment(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String attachmentName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| attachmentName | Имя вложения |

