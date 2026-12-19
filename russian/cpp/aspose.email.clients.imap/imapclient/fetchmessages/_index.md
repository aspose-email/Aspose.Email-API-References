---
title: "Aspose::Email::Clients::Imap::ImapClient::FetchMessages метод"
linktitle: "FetchMessages"
articleTitle: "FetchMessages"
second_title: "Aspose.Email for C++"
description: "Получает сообщения"
type: docs
weight: 1130
url: /ru/cpp/aspose.email.clients.imap/imapclient/fetchmessages/
---

## FetchMessages (1 of 4) {#fetchmessages_1}

Получает сообщения

**Returns:** List of MailMessage objects

```cpp
FetchMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumbers)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumbers | Последовательные номера сообщений |

---

## FetchMessages (2 of 4) {#fetchmessages_2}

Получает сообщения

**Returns:** List of MailMessage objects

```cpp
FetchMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uids)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uids | Последовательные номера сообщений |

---

## FetchMessages (3 of 4) {#fetchmessages_3}

Получает сообщения

**Returns:** List of MailMessage objects

```cpp
FetchMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumbers)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumbers | Последовательные номера сообщений |

---

## FetchMessages (4 of 4) {#fetchmessages_4}

Получает сообщения

**Returns:** List of MailMessage objects

```cpp
FetchMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uids)
```

| Параметр | Описание |
| --- | --- |
| uids | Последовательные номера сообщений |

