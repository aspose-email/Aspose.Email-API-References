---
title: "Aspose::Email::Storage::Mbox::MboxrdStorageWriter::WriteMessage метод"
linktitle: "WriteMessage"
articleTitle: "WriteMessage"
second_title: "Aspose.Email for C++"
description: "Записывает сообщение в базовый поток хранилища."
type: docs
weight: 10
url: /ru/cpp/aspose.email.storage.mbox/mboxrdstoragewriter/writemessage/
---

## WriteMessage (1 of 2) {#writemessage_1}

Записывает сообщение в базовый поток хранилища.

**Returns:** The string identifier of added message.

```cpp
WriteMessage(System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Сообщение, в которое нужно записать. |

---

## WriteMessage (2 of 2) {#writemessage_2}

Записывает сообщение в базовый поток хранилища.

**Returns:** The string identifier of added message.

```cpp
WriteMessage(System::SharedPtr < MailMessage > message, System::String & fromMarker)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Сообщение, в которое нужно записать. |
| fromMarker | Получает From Marker при записи файла MBox Storage. |

