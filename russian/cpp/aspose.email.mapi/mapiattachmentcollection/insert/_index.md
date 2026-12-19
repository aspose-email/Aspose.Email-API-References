---
title: "Aspose::Email::Mapi::MapiAttachmentCollection::Insert метод"
linktitle: "Insert"
articleTitle: "Insert"
second_title: "Aspose.Email for C++"
description: "Вставляет элемент в T:System::Collections::ObjectModel::Collection`1 по указанному индексу."
type: docs
weight: 60
url: /ru/cpp/aspose.email.mapi/mapiattachmentcollection/insert/
---

## Insert (1 of 2) {#insert_1}

Вставляет элемент в T:System::Collections::ObjectModel::Collection`1 по указанному индексу.

**Returns:** void Aspose::Email::Mapi::

```cpp
Insert(int32_t index, const System::SharedPtr < MapiAttachment > & item)
```

| Параметр | Описание |
| --- | --- |
| индекс | Нулевой индекс, по которому следует вставить элемент. |
| item | Объект для вставки. Значение может быть null для ссылочных типов. |

---

## Insert (2 of 2) {#insert_2}

Вставляет сообщение в виде вложения в MapiAttachmentCollection по указанному индексу.

**Returns:** void Aspose::Email::Mapi::

```cpp
Insert(int32_t index, System::String name, System::SharedPtr < MapiMessage > msg)
```

| Параметр | Описание |
| --- | --- |
| индекс | Нулевой индекс, по которому следует вставить. |
| имя | Имя вложения. |
| msg | Объект MapiMessage, представляющий вложенное сообщение. |

