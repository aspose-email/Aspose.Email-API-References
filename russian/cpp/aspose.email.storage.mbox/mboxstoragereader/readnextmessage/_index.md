---
title: "метод Aspose::Email::Storage::Mbox::MboxStorageReader::ReadNextMessage"
linktitle: "ReadNextMessage"
articleTitle: "ReadNextMessage"
second_title: "Aspose.Email for C++"
description: "Читает следующее сообщение из базового потока хранилища."
type: docs
weight: 150
url: /ru/cpp/aspose.email.storage.mbox/mboxstoragereader/readnextmessage/
---

## ReadNextMessage (1 of 5) {#readnextmessage_1}

Читает следующее сообщение из базового потока хранилища.

**Returns:** A MailMessage object if it can be read or null if no more messages are available.

```cpp
ReadNextMessage()
```

---

## ReadNextMessage (2 of 5) {#readnextmessage_2}

Читает следующее сообщение из базового потока хранилища.

**Returns:** A MailMessage object if it can be read or null if no more messages are available.

```cpp
ReadNextMessage(System::SharedPtr < EmlLoadOptions > options)
```

| Параметр | Описание |
| --- | --- |
| options | Указывает EmlLoadOptions при чтении сообщения из хранилища Mbox. |

---

## ReadNextMessage (3 of 5) {#readnextmessage_3}

Реализовано в Aspose::Email::Storage::Mbox::MboxrdStorageReader и Aspose::Email::Storage::Mbox::MboxoStorageReader.

**Returns:** virtual System::SharedPtr < MailMessage > Aspose::Email::Storage::Mbox::

```cpp
ReadNextMessage(System::SharedPtr < EmlLoadOptions > options, int32_t count)
```

| Параметр | Описание |
| --- | --- |
| options |  |
| количество |  |

---

## ReadNextMessage (4 of 5) {#readnextmessage_4}

Читает следующее сообщение из базового потока хранилища.

**Returns:** A MailMessage object if it can be read or null if no more messages are available.

```cpp
ReadNextMessage(System::String & fromMarker)
```

| Параметр | Описание |
| --- | --- |
| fromMarker | Получает маркер From при разборе файла хранилища MBox. |

---

## ReadNextMessage (5 of 5) {#readnextmessage_5}

Читает следующее сообщение из базового потока хранилища.

**Returns:** A MailMessage object if it can be read or null if no more messages are available.

```cpp
ReadNextMessage(System::String & fromMarker, System::SharedPtr < EmlLoadOptions > options)
```

| Параметр | Описание |
| --- | --- |
| fromMarker | Получает маркер From при разборе файла хранилища MBox. |
| options | Указывает EmlLoadOptions при чтении сообщения из хранилища Mbox. |

