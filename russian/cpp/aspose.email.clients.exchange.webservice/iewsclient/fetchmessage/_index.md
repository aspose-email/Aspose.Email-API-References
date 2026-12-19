---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::FetchMessage метод"
linktitle: "FetchMessage"
articleTitle: "FetchMessage"
second_title: "Aspose.Email for C++"
description: "Получает сообщение."
type: docs
weight: 460
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/fetchmessage/
---

## FetchMessage (1 of 2) {#fetchmessage_1}

Получает сообщение.

**Returns:** Returns a message

```cpp
FetchMessage(System::String messageUri)
```

| Параметр | Описание |
| --- | --- |
| messageUri | URI сообщения. |

---

## FetchMessage (2 of 2) {#fetchmessage_2}

Получает сообщение с сервера

**Returns:** MailMessage that represents e-mail message, if custom properties have been found and set you can access them using MailMessage::Headers collection.

```cpp
FetchMessage(System::String messageUri, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < Mapi::PropertyDescriptor >>> extendedProperties)
```

| Параметр | Описание |
| --- | --- |
| messageUri | URI сообщения |
| extendedProperties | Перечисление расширенных свойств |

