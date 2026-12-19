---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::FetchMessages метод"
linktitle: "FetchMessages"
articleTitle: "FetchMessages"
second_title: "Aspose.Email for C++"
description: "Получает указанные сообщения."
type: docs
weight: 470
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/fetchmessages/
---

## FetchMessages (1 of 4) {#fetchmessages_1}

Получает указанные сообщения.

**Returns:** A MailMessageCollection containing fetched messages

```cpp
FetchMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ExchangeMessageInfo >>> messageInfos)
```

| Параметр | Описание |
| --- | --- |
| messageInfos | IEnumerable<ExchangeMessageInfo> \"/> сообщений для получения |

---

## FetchMessages (2 of 4) {#fetchmessages_2}

Получает указанные сообщения.

**Returns:** A MailMessageCollection containing fetched messages

```cpp
FetchMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uris)
```

| Параметр | Описание |
| --- | --- |
| uris | Коллекция StringCollection, содержащая URI сообщений для извлечения |

---

## FetchMessages (3 of 4) {#fetchmessages_3}

Получает указанные сообщения.

**Returns:** A MailMessageCollection containing fetched messages

```cpp
FetchMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uris, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < Mapi::PropertyDescriptor >>> extendedProperties)
```

| Параметр | Описание |
| --- | --- |
| uris | Коллекция StringCollection, содержащая URI сообщений для извлечения |
| extendedProperties | Перечисление расширенных свойств |

---

## FetchMessages (4 of 4) {#fetchmessages_4}

Получает указанные сообщения.

**Returns:** A MailMessageCollection containing fetched messages

```cpp
FetchMessages(System::SharedPtr < System::Collections::Specialized::StringCollection > messageUris)
```

| Параметр | Описание |
| --- | --- |
| messageUris | Коллекция StringCollection, содержащая URI сообщений для извлечения |

