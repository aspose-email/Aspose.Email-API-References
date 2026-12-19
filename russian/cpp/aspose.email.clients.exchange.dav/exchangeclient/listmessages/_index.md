---
title: "Aspose::Email::Clients::Exchange::Dav::ExchangeClient::ListMessages метод"
linktitle: "ListMessages"
articleTitle: "ListMessages"
second_title: "Aspose.Email for C++"
description: "Перечисляет сообщения."
type: docs
weight: 310
url: /ru/cpp/aspose.email.clients.exchange.dav/exchangeclient/listmessages/
---

## ListMessages (1 of 8) {#listmessages_1}

Перечисляет сообщения.

**Returns:** A ExchangeMessageInfoCollection

```cpp
ListMessages(System::String folder)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка. |

---

## ListMessages (2 of 8) {#listmessages_2}

Перечислите сообщения в указанной папке

**Returns:** A collection of message info

```cpp
ListMessages(System::String folder, bool recursive)
```

| Параметр | Описание |
| --- | --- |
| папка | URI папки |
| рекурсивный | Указывает, требуется ли рекурсивное перечисление. |

---

## ListMessages (3 of 8) {#listmessages_3}

Перечисляет почтовые сообщения в указанной папке.

**Returns:** A ExchangeMessageInfoCollection collection.

```cpp
ListMessages(System::String folder, ExchangeListMessagesOptions options)
```

| Параметр | Описание |
| --- | --- |
| папка | URL папки |
| options | Указывает настройки перечисления |

---

## ListMessages (4 of 8) {#listmessages_4}

Перечисляет сообщения.

**Returns:** A ExchangeMessageInfoCollection

```cpp
ListMessages(System::String folder, int32_t maxNumberOfMessages)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка. |
| maxNumberOfMessages | Максимальное количество сообщений |

---

## ListMessages (5 of 8) {#listmessages_5}

Перечислите сообщения в указанной папке

**Returns:** A collection of message info

```cpp
ListMessages(System::String folder, int32_t maxNumberOfMessages, ExchangeListMessagesOptions options)
```

| Параметр | Описание |
| --- | --- |
| папка | URI папки |
| maxNumberOfMessages | Максимальное количество сообщений |
| options | Указывает настройки перечисления |

---

## ListMessages (6 of 8) {#listmessages_6}

Перечисляет сообщения.

**Returns:** The message info collection.

```cpp
ListMessages(System::String folder, System::SharedPtr < Tools::Search::MailQuery > query, bool recursive)
```

| Параметр | Описание |
| --- | --- |
| папка | URI папки, содержащей сообщения. |
| запрос | MailQuery, представляющий критерии поиска. |
| рекурсивный | Указывает, требуется ли рекурсивное перечисление. |

---

## ListMessages (7 of 8) {#listmessages_7}

Перечисляет сообщения.

**Returns:** System::SharedPtr < ExchangeMessageInfoCollection > Aspose::Email::Clients::Exchange::Dav::

```cpp
ListMessages(System::String folder, System::String messageClass, bool recursive)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка. |
| messageClass | Класс сообщения. |
| рекурсивный | если установлено в true [рекурсивно]. |

---

## ListMessages (8 of 8) {#listmessages_8}

Перечисляет сообщения.

**Returns:** System::SharedPtr < ExchangeMessageInfoCollection > Aspose::Email::Clients::Exchange::Dav::

```cpp
ListMessages(System::String folder, System::String query)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка. |
| запрос | Запрос. |

