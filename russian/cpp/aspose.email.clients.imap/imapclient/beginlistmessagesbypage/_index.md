---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginListMessagesByPage метод"
linktitle: "BeginListMessagesByPage"
articleTitle: "BeginListMessagesByPage"
second_title: "Aspose.Email for C++"
description: "Начинает асинхронное получение списка сообщений"
type: docs
weight: 320
url: /ru/cpp/aspose.email.clients.imap/imapclient/beginlistmessagesbypage/
---

## BeginListMessagesByPage (1 of 2) {#beginlistmessagesbypage_1}

Начинает асинхронное получение списка сообщений

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessagesByPage(int32_t itemsPerPage, int32_t pageOffset, System::SharedPtr < PageSettingsAsync > settings)
```

| Параметр | Описание |
| --- | --- |
| itemsPerPage | Количество элементов на странице |
| pageOffset | Смещение следующей страницы в представлении |
| настройки | Настройки. |

---

## BeginListMessagesByPage (2 of 2) {#beginlistmessagesbypage_2}

Начинает асинхронное получение списка сообщений

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessagesByPage(System::SharedPtr < Tools::Search::MailQuery > query, System::SharedPtr < PageInfo > pageInfo, System::SharedPtr < PageSettingsAsync > settings)
```

| Параметр | Описание |
| --- | --- |
| запрос | MailQuery, представляющий запрос поиска. |
| pageInfo | Следующая страница для получения. |
| настройки | Настройки. |

