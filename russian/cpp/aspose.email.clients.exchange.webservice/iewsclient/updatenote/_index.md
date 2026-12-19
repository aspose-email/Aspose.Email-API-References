---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::UpdateNote метод"
linktitle: "UpdateNote"
articleTitle: "UpdateNote"
second_title: "Aspose.Email for C++"
description: "Обновляет указанную заметку."
type: docs
weight: 1560
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/updatenote/
---

## UpdateNote (1 of 3) {#updatenote_1}

Обновляет указанную заметку.

**Returns:** Note uri.

```cpp
UpdateNote(System::SharedPtr < Mapi::MapiNote > note)
```

| Параметр | Описание |
| --- | --- |
| заметка | MapiNote, содержащий информацию о заметке. |

---

## UpdateNote (2 of 3) {#updatenote_2}

Обновляет указанную заметку.

**Returns:** Note uri.

```cpp
UpdateNote(System::String uri, System::SharedPtr < Mapi::MapiNote > note)
```

| Параметр | Описание |
| --- | --- |
| uri | Идентификатор заметки |
| заметка | MapiNote, содержащий информацию о заметке. |

---

## UpdateNote (3 of 3) {#updatenote_3}

Обновляет указанную заметку.

**Returns:** Note uri.

```cpp
UpdateNote(System::String uri, System::SharedPtr < Mapi::MapiNote > note, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < Mapi::PropertyDescriptor >>> additionalProperties)
```

| Параметр | Описание |
| --- | --- |
| uri | Идентификатор заметки |
| заметка | MapiNote, содержащий информацию о заметке. |
| additionalProperties | Дополнительные свойства MAPI, которые могут использоваться в объекте MAPI. |

