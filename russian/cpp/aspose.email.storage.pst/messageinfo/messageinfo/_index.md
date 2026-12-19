---
title: "Aspose::Email::Storage::Pst::MessageInfo::MessageInfo конструктор"
linktitle: "MessageInfo"
articleTitle: "MessageInfo"
second_title: "Aspose.Email for C++"
description: "Инициализирует новый экземпляр класса MessageInfo."
type: docs
weight: 10
url: /ru/cpp/aspose.email.storage.pst/messageinfo/messageinfo/
---

## MessageInfo (1 of 3) {#messageinfo_1}

Инициализирует новый экземпляр класса MessageInfo.

**Returns:** Aspose::Email::Storage::Pst::

```cpp
MessageInfo()
```

---

## MessageInfo (2 of 3) {#messageinfo_2}

Инициализирует новый экземпляр класса MessageInfo.

**Returns:** Aspose::Email::Storage::Pst::

```cpp
MessageInfo(System::SharedPtr < Ltp::Item > item, System::SharedPtr < Ndb::NodeId > parentNodeId, System::ArrayPtr< uint8_t > pstRecordKey, FileFormat format)
```

| Параметр | Описание |
| --- | --- |
| item | Элемент. |
| parentNodeId | Идентификатор родительского узла. |
| pstRecordKey | Ключ записи PST. |
| xmlQuery | XML-запрос. |

---

## MessageInfo (3 of 3) {#messageinfo_3}

Инициализирует новый экземпляр класса MessageInfo.

**Returns:** Aspose::Email::Storage::Pst::

```cpp
MessageInfo(System::SharedPtr < System::Collections::Generic::IEnumerator< System::SharedPtr < Ltp::PropertyInfo >>> enumerator, System::SharedPtr < Ndb::NodeId > msgNodeId, System::SharedPtr < Ndb::NodeId > parentNodeId, System::ArrayPtr< uint8_t > pstRecordKey, FileFormat format)
```

| Параметр | Описание |
| --- | --- |
| enumerator | Перечислитель. |
| msgNodeId | Идентификатор узла MSG. |
| parentNodeId | Идентификатор родительского узла. |
| pstRecordKey | Ключ записи PST. |

