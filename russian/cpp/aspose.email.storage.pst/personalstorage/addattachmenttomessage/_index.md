---
title: "Aspose::Email::Storage::Pst::PersonalStorage::AddAttachmentToMessage метод"
linktitle: "AddAttachmentToMessage"
articleTitle: "AddAttachmentToMessage"
second_title: "Aspose.Email for C++"
description: "Добавляет вложение к указанному сообщению, используя файл, расположенный по предоставленному пути."
type: docs
weight: 10
url: /ru/cpp/aspose.email.storage.pst/personalstorage/addattachmenttomessage/
---

## AddAttachmentToMessage (1 of 4) {#addattachmenttomessage_1}

Добавляет вложение к указанному сообщению, используя файл, расположенный по предоставленному пути.

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
AddAttachmentToMessage(System::SharedPtr < MessageInfo > messageInfo, System::String filePath)
```

| Параметр | Описание |
| --- | --- |
| messageInfo | Объект MessageInfo, представляющий целевое сообщение. |
| filePath | Полный путь к файлу, который будет добавлен в виде вложения. |

---

## AddAttachmentToMessage (2 of 4) {#addattachmenttomessage_2}

Добавляет вложение к указанному сообщению, используя предоставленный поток в качестве содержимого вложения.

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
AddAttachmentToMessage(System::SharedPtr < MessageInfo > messageInfo, System::String name, System::SharedPtr < System::IO::Stream > stream)
```

| Параметр | Описание |
| --- | --- |
| messageInfo | Объект MessageInfo, представляющий целевое сообщение. |
| имя | Имя добавляемого вложения. |
| поток | Поток, содержащий данные вложения. |

---

## AddAttachmentToMessage (3 of 4) {#addattachmenttomessage_3}

Добавляет вложение к сообщению, идентифицированному указанным идентификатором записи, используя файл, расположенный по предоставленному пути.

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
AddAttachmentToMessage(System::String entryId, System::String filePath)
```

| Параметр | Описание |
| --- | --- |
| entryId | Идентификатор записи целевого сообщения. |
| filePath | Полный путь к файлу, который будет добавлен в виде вложения. |

---

## AddAttachmentToMessage (4 of 4) {#addattachmenttomessage_4}

Добавляет вложение к сообщению, идентифицированному указанным идентификатором записи, используя предоставленный поток.

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
AddAttachmentToMessage(System::String entryId, System::String name, System::SharedPtr < System::IO::Stream > stream)
```

| Параметр | Описание |
| --- | --- |
| entryId | Идентификатор записи целевого сообщения. |
| имя | Имя добавляемого вложения. |
| поток | Поток, содержащий данные вложения. |

