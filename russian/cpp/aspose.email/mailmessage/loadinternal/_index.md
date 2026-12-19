---
title: "Aspose::Email::MailMessage::LoadInternal метод"
linktitle: "LoadInternal"
articleTitle: "LoadInternal"
second_title: "Aspose.Email for C++"
description: "Загрузить сообщение из потока."
type: docs
weight: 700
url: /ru/cpp/aspose.email/mailmessage/loadinternal/
---

## LoadInternal (1 of 2) {#loadinternal_1}

Загрузить сообщение из потока. ПРИМЕЧАНИЕ!!! Вызовите этот метод, если вам не нужно увеличивать кредит потребления клиента для Dynabic.Metered.

**Returns:** E-mail message

```cpp
LoadInternal(System::SharedPtr < System::IO::Stream > stream)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток, представляющий сообщение в формате eml или msg |

---

## LoadInternal (2 of 2) {#loadinternal_2}

Загрузить сообщение из потока с дополнительными параметрами. ПРИМЕЧАНИЕ!!! Вызовите этот метод, если вам не нужно увеличивать кредит потребления клиента для Dynabic.Metered.

**Returns:** Mail message MailMessage .

```cpp
LoadInternal(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < LoadOptions > options)
```

| Параметр | Описание |
| --- | --- |
| поток | Исходный поток System::IO::Stream . |
| options | Дополнительные параметры LoadOptions . |

