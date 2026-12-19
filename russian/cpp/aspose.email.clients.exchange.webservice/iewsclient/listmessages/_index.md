---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ListMessages метод"
linktitle: "ListMessages"
articleTitle: "ListMessages"
second_title: "Aspose.Email for C++"
description: "Получить сообщения в папке входящие."
type: docs
weight: 1010
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/listmessages/
---

## ListMessages (1 of 14) {#listmessages_1}

Получить сообщения в папке входящие.

**Returns:** ExchangeMessageInfoCollection from inbox folder.

```cpp
ListMessages()
```

---

## ListMessages (2 of 14) {#listmessages_2}

Получить сообщения в указанной папке.

**Returns:** ExchangeMessageInfoCollection that contains messages with.

```cpp
ListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> iDs)
```

| Параметр | Описание |
| --- | --- |
| iDs | Перечисление идентификаторов сообщений |

---

## ListMessages (3 of 14) {#listmessages_3}

Перечисляет сообщения.

**Returns:** A ExchangeMessageInfoCollection

```cpp
ListMessages(System::String folder)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка. |

---

## ListMessages (4 of 14) {#listmessages_4}

Перечислите сообщения в указанной папке

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder

```cpp
ListMessages(System::String folder, bool recursive)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка для поиска сообщений |
| рекурсивный | Указывает, требуется ли рекурсивный вывод |

---

## ListMessages (5 of 14) {#listmessages_5}

Перечисляет сообщения.

**Returns:** A ExchangeMessageInfoCollection

```cpp
ListMessages(System::String folder, ExchangeListMessagesOptions options)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка. |
| options | Указывает настройки перечисления |

---

## ListMessages (6 of 14) {#listmessages_6}

Перечислите сообщения в указанной папке

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder

```cpp
ListMessages(System::String folder, ExchangeListMessagesOptions options, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < Mapi::PropertyDescriptor >>> extendedProperties)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка для поиска сообщений |
| options | Указывает настройки перечисления |
| extendedProperties | Расширенные свойства полученных сообщений |

---

## ListMessages (7 of 14) {#listmessages_7}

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

## ListMessages (8 of 14) {#listmessages_8}

Перечисляет сообщения.

**Returns:** A ExchangeMessageInfoCollection

```cpp
ListMessages(System::String folder, int32_t maxNumberOfMessages, ExchangeListMessagesOptions options)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка. |
| maxNumberOfMessages | Максимальное количество сообщений |
| options | Указывает настройки перечисления |

---

## ListMessages (9 of 14) {#listmessages_9}

Перечисляет сообщения.

**Returns:** A ExchangeMessageInfoCollection

```cpp
ListMessages(System::String folder, int32_t maxNumberOfMessages, System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка. |
| extendedProperties | Расширенные свойства полученных сообщений |

---

## ListMessages (10 of 14) {#listmessages_10}

Получить сообщения в указанной папке.

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessages(System::String folder, int32_t maxNumberOfMessages, System::SharedPtr < Tools::Search::MailQuery > query, bool recursive)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка для поиска сообщений. |
| maxNumberOfMessages | Максимальное количество сообщений. |
| запрос | MailQuery, представляющий критерии поиска сообщений. |
| рекурсивный | Указывает, требуется ли рекурсивное перечисление. |

---

## ListMessages (11 of 14) {#listmessages_11}

Получить сообщения в указанной папке.

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessages(System::String folder, System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка для поиска сообщений. |
| запрос | MailQuery, представляющий критерии поиска сообщений. |
| extendedProperties | Расширенные свойства полученных сообщений |

---

## ListMessages (12 of 14) {#listmessages_12}

Получить сообщения в указанной папке.

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessages(System::String folder, System::SharedPtr < Tools::Search::MailQuery > query, bool recursive)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка для поиска сообщений. |
| запрос | MailQuery, представляющий критерии поиска сообщений. |
| рекурсивный | Указывает, требуется ли рекурсивное перечисление. |

---

## ListMessages (13 of 14) {#listmessages_13}

Перечислите сообщения в указанной папке

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder

```cpp
ListMessages(System::String mailbox, System::String folder, bool recursive)
```

| Параметр | Описание |
| --- | --- |
| почтовый ящик | Почтовый ящик, используемый для инициализации класса идентификатора папки. |
| папка | Папка для поиска сообщений |
| рекурсивный | Указывает, требуется ли рекурсивный вывод |

---

## ListMessages (14 of 14) {#listmessages_14}

Получить сообщения в указанной папке.

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessages(System::String mailbox, System::String folder, System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| почтовый ящик | Почтовый ящик, используемый для инициализации класса идентификатора папки. |
| папка | Папка для поиска сообщений. |
| запрос | MailQuery, представляющий критерии поиска сообщений. |

