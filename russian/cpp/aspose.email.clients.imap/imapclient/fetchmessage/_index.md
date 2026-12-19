---
title: "Aspose::Email::Clients::Imap::ImapClient::FetchMessage метод"
linktitle: "FetchMessage"
articleTitle: "FetchMessage"
second_title: "Aspose.Email for C++"
description: "Получает сообщение"
type: docs
weight: 1120
url: /ru/cpp/aspose.email.clients.imap/imapclient/fetchmessage/
---

## FetchMessage (1 of 6) {#fetchmessage_1}

Получает сообщение

**Returns:** MailMessage that represents e-mail message

```cpp
FetchMessage(int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |

---

## FetchMessage (2 of 6) {#fetchmessage_2}

Получает сообщение

**Returns:** MailMessage that represents e-mail message

```cpp
FetchMessage(int32_t sequenceNumber, bool ignoreAttachment)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| ignoreAttachment | Значение, определяющее, должны ли вложения не загружаться. Если оно установлено в true, то загружаются только заголовки сообщения, тело сообщения и информация о вложениях. Содержимое вложений не загружается |

---

## FetchMessage (3 of 6) {#fetchmessage_3}

Получает сообщение

**Returns:** MailMessage that represents e-mail message

```cpp
FetchMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |

---

## FetchMessage (4 of 6) {#fetchmessage_4}

Получает сообщение

**Returns:** MailMessage that represents e-mail message

```cpp
FetchMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, bool ignoreAttachment)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| ignoreAttachment | Значение, определяющее, должны ли вложения не загружаться. Если оно установлено в true, то загружаются только заголовки сообщения, тело сообщения и информация о вложениях. Содержимое вложений не загружается |

---

## FetchMessage (5 of 6) {#fetchmessage_5}

Получает сообщение

**Returns:** MailMessage that represents e-mail message

```cpp
FetchMessage(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |

---

## FetchMessage (6 of 6) {#fetchmessage_6}

Получает сообщение

**Returns:** MailMessage that represents e-mail message

```cpp
FetchMessage(System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |

