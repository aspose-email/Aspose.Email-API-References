---
title: "Aspose::Email::Mapi::MapiAttachment::MapiAttachment конструктор"
linktitle: "MapiAttachment"
articleTitle: "MapiAttachment"
second_title: "Aspose.Email for C++"
description: "Инициализирует новый экземпляр класса MapiAttachment."
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi/mapiattachment/mapiattachment/
---

## MapiAttachment (1 of 8) {#mapiattachment_1}

Инициализирует новый экземпляр класса MapiAttachment.

**Returns:** Aspose::Email::Mapi::

```cpp
MapiAttachment()
```

---

## MapiAttachment (2 of 8) {#mapiattachment_2}

Инициализирует новый экземпляр класса MapiAttachment.

**Returns:** Aspose::Email::Mapi::

```cpp
MapiAttachment(System::String itemId, System::String attachName, System::ArrayPtr< uint8_t > attachData, int32_t count)
```

| Параметр | Описание |
| --- | --- |
| itemId | Идентификатор вложения |
| attachName | Имя вложения. |
| attachData | Данные вложения. |
| количество | Количество вложений. |

---

## MapiAttachment (3 of 8) {#mapiattachment_3}

Инициализирует новый экземпляр класса MapiAttachment.

**Returns:** Aspose::Email::Mapi::

```cpp
MapiAttachment(System::String itemId, System::String attachName, System::ArrayPtr< uint8_t > attachData, System::String mediaType, int32_t count)
```

| Параметр | Описание |
| --- | --- |
| itemId | Идентификатор вложения |
| attachName | Имя вложения. |
| attachData | Данные вложения. |
| mediaType | Имя типа медиа. |
| количество | Количество вложений. |

---

## MapiAttachment (4 of 8) {#mapiattachment_4}

Инициализирует новый экземпляр класса MapiAttachment.

**Returns:** Aspose::Email::Mapi::

```cpp
MapiAttachment(System::String attachName, System::ArrayPtr< uint8_t > attachData, int32_t count, OutlookMessageFormat format, bool preserveDates, int32_t codePage)
```

| Параметр | Описание |
| --- | --- |
| attachName | Имя вложения. |
| attachData | Данные вложения. |
| количество | Количество. |
| format | Формат. |
| preserveDates | Если установлено в true [preserve dates]. |
| codePage |  |

---

## MapiAttachment (5 of 8) {#mapiattachment_5}

Инициализирует новый экземпляр класса MapiAttachment.

**Returns:** Aspose::Email::Mapi::

```cpp
MapiAttachment(System::String attachName, System::SharedPtr < MapiMessageItemBase > attachMsg, int32_t count, OutlookMessageFormat format, bool preserveDates, int32_t codePage)
```

| Параметр | Описание |
| --- | --- |
| attachName | Имя вложения. |
| attachMsg |  |
| количество | Количество. |
| format | Формат. |
| preserveDates | Если установлено в true [preserve dates]. |
| codePage |  |

---

## MapiAttachment (6 of 8) {#mapiattachment_6}

Инициализирует новый экземпляр класса MapiAttachment.

**Returns:** Aspose::Email::Mapi::

```cpp
MapiAttachment(System::String attachName, System::String attachContentId, System::ArrayPtr< uint8_t > attachData, int32_t count, OutlookMessageFormat format, bool preserveDates)
```

| Параметр | Описание |
| --- | --- |
| attachName | Имя вложения. |
| attachContentId | ContentId вложения. |
| attachData | Данные вложения. |
| количество | Количество. |
| format | Формат. |
| preserveDates | Если установлено в true [preserve dates]. |

---

## MapiAttachment (7 of 8) {#mapiattachment_7}

Инициализирует новый экземпляр класса MapiAttachment.

**Returns:** Aspose::Email::Mapi::

```cpp
MapiAttachment(System::String attachName, System::SharedPtr < MapiMessage > attachMsg, int32_t count, OutlookMessageFormat format, bool preserveDates)
```

| Параметр | Описание |
| --- | --- |
| attachName | Имя вложения. |
| attachMsg | Сообщение mapi, которое будет вложено. |
| количество | Количество. |
| format | Формат. |
| preserveDates | Если установлено в true [preserve dates]. |

---

## MapiAttachment (8 of 8) {#mapiattachment_8}

**Returns:** Aspose::Email::Mapi::

```cpp
MapiAttachment(System::SharedPtr < ReferenceAttachment > refAttach, int32_t codePage, int32_t count, OutlookMessageFormat format, bool preserveDates)
```

| Параметр | Описание |
| --- | --- |
| refAttach |  |
| codePage |  |
| количество |  |
| format |  |
| preserveDates |  |

