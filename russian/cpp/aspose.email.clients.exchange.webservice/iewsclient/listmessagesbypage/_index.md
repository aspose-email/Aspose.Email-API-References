---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ListMessagesByPage метод"
linktitle: "ListMessagesByPage"
articleTitle: "ListMessagesByPage"
second_title: "Aspose.Email for C++"
description: "Получить сообщения в указанной папке."
type: docs
weight: 1020
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/listmessagesbypage/
---

## ListMessagesByPage (1 of 7) {#listmessagesbypage_1}

Получить сообщения в указанной папке.

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessagesByPage(System::String folder, int32_t itemsPerPage)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка для поиска сообщений. |
| itemsPerPage | Количество элементов на странице |

---

## ListMessagesByPage (2 of 7) {#listmessagesbypage_2}

Получить сообщения в указанной папке.

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessagesByPage(System::String folder, int32_t itemsPerPage, int32_t offset)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка для поиска сообщений. |
| itemsPerPage | Количество элементов на странице |
| offset | Смещение следующей страницы в представлении |

---

## ListMessagesByPage (3 of 7) {#listmessagesbypage_3}

Получить сообщения в указанной папке.

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessagesByPage(System::String folder, int32_t itemsPerPage, int32_t pageOffset, ExchangeListMessagesOptions options)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка для поиска сообщений. |
| itemsPerPage | Количество элементов на странице |
| pageOffset | Смещение следующего элемента в представлении |
| options | Указывает настройки перечисления |

---

## ListMessagesByPage (4 of 7) {#listmessagesbypage_4}

Получить сообщения в указанной папке.

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessagesByPage(System::String folder, System::SharedPtr < PageInfo > pageInfo)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка для поиска сообщений. |
| pageInfo | Информация о странице |

---

## ListMessagesByPage (5 of 7) {#listmessagesbypage_5}

Получить сообщения в указанной папке.

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessagesByPage(System::String folder, System::SharedPtr < PageInfo > pageInfo, ExchangeListMessagesOptions options)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка для поиска сообщений. |
| pageInfo | Информация о странице |
| options | Указывает настройки перечисления |

---

## ListMessagesByPage (6 of 7) {#listmessagesbypage_6}

Получить сообщения в указанной папке.

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessagesByPage(System::String folder, System::SharedPtr < Tools::Search::MailQuery > query, int32_t itemsPerPage)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка для поиска сообщений. |
| запрос | MailQuery, представляющий критерии поиска. |
| itemsPerPage | Количество элементов на странице |

---

## ListMessagesByPage (7 of 7) {#listmessagesbypage_7}

Получить сообщения в указанной папке.

**Returns:** ExchangeMessageInfoCollection that contains messages from the specified folder.

```cpp
ListMessagesByPage(System::String folder, System::SharedPtr < Tools::Search::MailQuery > query, int32_t itemsPerPage, int32_t offset)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка для поиска сообщений. |
| запрос | MailQuery, представляющий критерии поиска. |
| itemsPerPage | Количество элементов на странице |
| offset | Смещение следующей страницы в представлении |

