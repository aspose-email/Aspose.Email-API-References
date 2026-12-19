---
title: "Aspose::Email::Clients::Imap::ImapClient::ListMessagesByPage метод"
linktitle: "ListMessagesByPage"
articleTitle: "ListMessagesByPage"
second_title: "Aspose.Email for C++"
description: "Получает список сообщений"
type: docs
weight: 1600
url: /ru/cpp/aspose.email.clients.imap/imapclient/listmessagesbypage/
---

## ListMessagesByPage (1 of 4) {#listmessagesbypage_1}

Получает список сообщений

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
ListMessagesByPage(int32_t itemsPerPage, int32_t pageOffset, System::SharedPtr < PageSettings > settings)
```

| Параметр | Описание |
| --- | --- |
| itemsPerPage | Количество элементов на странице |
| pageOffset | Смещение следующей страницы в представлении |
| настройки | Настройки. |

---

## ListMessagesByPage (2 of 4) {#listmessagesbypage_2}

Получает список сообщений

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
ListMessagesByPage(int32_t itemsPerPage, System::SharedPtr < PageSettings > settings)
```

| Параметр | Описание |
| --- | --- |
| itemsPerPage | Количество элементов на странице |
| настройки | Настройки. |

---

## ListMessagesByPage (3 of 4) {#listmessagesbypage_3}

Получает список сообщений

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
ListMessagesByPage(System::SharedPtr < PageInfo > pageInfo, System::SharedPtr < PageSettings > settings)
```

| Параметр | Описание |
| --- | --- |
| pageInfo | Следующая страница для получения. |
| настройки | Настройки. |

---

## ListMessagesByPage (4 of 4) {#listmessagesbypage_4}

Получает список сообщений

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
ListMessagesByPage(System::SharedPtr < Tools::Search::MailQuery > query, System::SharedPtr < PageInfo > pageInfo, System::SharedPtr < PageSettings > settings)
```

| Параметр | Описание |
| --- | --- |
| запрос | MailQuery, представляющий запрос поиска. |
| pageInfo | Следующая страница для получения. |
| настройки | Настройки. |

