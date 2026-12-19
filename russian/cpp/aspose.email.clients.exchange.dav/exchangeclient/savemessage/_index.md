---
title: "Aspose::Email::Clients::Exchange::Dav::ExchangeClient::SaveMessage метод"
linktitle: "SaveMessage"
articleTitle: "SaveMessage"
second_title: "Aspose.Email for C++"
description: "Сохраняет сообщение."
type: docs
weight: 410
url: /ru/cpp/aspose.email.clients.exchange.dav/exchangeclient/savemessage/
---

## SaveMessage (1 of 2) {#savemessage_1}

Сохраняет сообщение.

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
SaveMessage(System::String messageUri, System::SharedPtr < System::IO::Stream > stream)
```

| Параметр | Описание |
| --- | --- |
| messageUri | URI сообщения. |
| поток | Поток. |

---

## SaveMessage (2 of 2) {#savemessage_2}

Сохраняет почтовое сообщение, указанное uri, в локальную файловую систему. Файл почтового сообщения имеет формат, совместимый с RFC 822 (EML).

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
SaveMessage(System::String messageUri, System::String path)
```

| Параметр | Описание |
| --- | --- |
| messageUri | URI почтового сообщения |
| path | Целевой путь для сохранения сообщения |

