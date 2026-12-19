---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::FetchMapiMessages метод"
linktitle: "FetchMapiMessages"
articleTitle: "FetchMapiMessages"
second_title: "Aspose.Email for C++"
description: "Получает указанные сообщения."
type: docs
weight: 430
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/fetchmapimessages/
---

## FetchMapiMessages (1 of 2) {#fetchmapimessages_1}

Получает указанные сообщения.

**Returns:** virtual System::ArrayPtr< System::SharedPtr < Mapi::MapiMessage > > Aspose::Email::Clients::Exchange::WebService::

```cpp
FetchMapiMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uris)
```

| Параметр | Описание |
| --- | --- |
| uris | Коллекция IEnumerable<string> \"/> содержащих URI сообщений для извлечения</param> <returns>Массив <see cref=\"MapiMessage\">с полученными сообщениями |

---

## FetchMapiMessages (2 of 2) {#fetchmapimessages_2}

Получает указанные сообщения.

**Returns:** An array of MapiMessage containing fetched messages

```cpp
FetchMapiMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uris, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < Mapi::PropertyDescriptor >>> extendedProperties)
```

| Параметр | Описание |
| --- | --- |
| uris | Коллекция StringCollection, содержащая URI сообщений для извлечения |
| extendedProperties | Перечисление расширенных свойств |

