---
title: "Aspose::Email::Attachment::Attachment конструктор"
linktitle: "Вложение"
articleTitle: "Вложение"
second_title: "Aspose.Email for C++"
description: "Инициализирует новый экземпляр класса Attachment."
type: docs
weight: 10
url: /ru/cpp/aspose.email/attachment/attachment/
---

## Attachment (1 of 9) {#attachment_1}

Инициализирует новый экземпляр класса Attachment.

**Returns:** Aspose::Email::

```cpp
Attachment(System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| fileName | Имя файла. |

---

## Attachment (2 of 9) {#attachment_2}

Инициализирует новый экземпляр класса Attachment.

**Returns:** Aspose::Email::

```cpp
Attachment(System::String fileName, System::String mediaType)
```

| Параметр | Описание |
| --- | --- |
| fileName | Имя файла. |
| mediaType | Тип имени медиа‑типа. |

---

## Attachment (3 of 9) {#attachment_3}

Инициализирует новый экземпляр класса Attachment.

**Returns:** Aspose::Email::

```cpp
Attachment(System::String fileName, System::SharedPtr < Aspose::Email::Mime::ContentType > contentType)
```

| Параметр | Описание |
| --- | --- |
| fileName | Имя файла. |
| contentType | Тип ContentType. |

---

## Attachment (4 of 9) {#attachment_4}

Инициализирует новый экземпляр класса Attachment.

**Returns:** Aspose::Email::

```cpp
Attachment(System::SharedPtr < System::IO::Stream > contentStream, System::String name)
```

| Параметр | Описание |
| --- | --- |
| contentStream | Поток содержимого вложения. |
| имя | Имя вложения. |

---

## Attachment (5 of 9) {#attachment_5}

Инициализирует новый экземпляр класса Attachment.

**Returns:** Aspose::Email::

```cpp
Attachment(System::SharedPtr < System::IO::Stream > contentStream, System::String name, System::String mediaType)
```

| Параметр | Описание |
| --- | --- |
| contentStream | Поток содержимого вложения. |
| имя | Имя вложения. |
| mediaType | Имя типа медиа. |

---

## Attachment (6 of 9) {#attachment_6}

Инициализирует новый экземпляр класса Attachment.

**Returns:** Aspose::Email::

```cpp
Attachment(System::SharedPtr < System::IO::Stream > contentStream, System::SharedPtr < Aspose::Email::Mime::ContentType > contentType)
```

| Параметр | Описание |
| --- | --- |
| contentStream | Поток содержимого вложения. |
| contentType | Тип ContentType. |

---

## Attachment (7 of 9) {#attachment_7}

**Returns:** Aspose::Email::

```cpp
Attachment()
```

---

## Attachment (8 of 9) {#attachment_8}

**Returns:** Aspose::Email::

```cpp
Attachment(System::SharedPtr < System::IO::MemoryStream > content, System::SharedPtr < Aspose::Email::Mime::ContentType > contentType, System::String name, System::String contentLocation, System::String contentId)
```

| Параметр | Описание |
| --- | --- |
| content |  |
| contentType |  |
| имя |  |
| contentLocation |  |
| contentId |  |

---

## Attachment (9 of 9) {#attachment_9}

Инициализирует новый экземпляр класса Attachment.

**Returns:** Aspose::Email::

```cpp
Attachment(System::SharedPtr < Aspose::Email::Mime::MimePart > part)
```

| Параметр | Описание |
| --- | --- |
| part | MIME-часть вложения |

