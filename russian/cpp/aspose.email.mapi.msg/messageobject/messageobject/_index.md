---
title: "Aspose::Email::Mapi::Msg::MessageObject::MessageObject конструктор"
linktitle: "MessageObject"
articleTitle: "MessageObject"
second_title: "Aspose.Email for C++"
description: "Инициализирует новый экземпляр класса MessageObject, используемый внутри для вложенных сообщений."
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi.msg/messageobject/messageobject/
---

## MessageObject (1 of 3) {#messageobject_1}

Инициализирует новый экземпляр класса MessageObject, используемый внутри для вложенных сообщений.

**Returns:** Aspose::Email::Mapi::Msg::

```cpp
MessageObject(System::SharedPtr < MessageObjectPropertiesCollection > properties, System::SharedPtr < MessageObjectRecipientsCollection > recipients, System::SharedPtr < MessageObjectAttachmentsCollection > attachments)
```

| Параметр | Описание |
| --- | --- |
| свойства | Список свойств. |
| получатели | Список получателей. |
| вложения | Список вложений. |

---

## MessageObject (2 of 3) {#messageobject_2}

Инициализирует новый экземпляр класса MessageObject.

**Returns:** Aspose::Email::Mapi::Msg::

```cpp
MessageObject(System::SharedPtr < System::IO::Stream > stream, MessageObjectLoadFormat loadFormat)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток, из которого инициализировать этот объект. |
| loadFormat | Объект сообщения исходного формата хранится вместе с. |

---

## MessageObject (3 of 3) {#messageobject_3}

Инициализирует новый экземпляр класса MessageObject.

**Returns:** Aspose::Email::Mapi::Msg::

```cpp
MessageObject(System::String fileName, MessageObjectLoadFormat loadFormat)
```

| Параметр | Описание |
| --- | --- |
| fileName | Имя файла, из которого читать. |
| loadFormat | Объект сообщения исходного формата хранится вместе с. |

