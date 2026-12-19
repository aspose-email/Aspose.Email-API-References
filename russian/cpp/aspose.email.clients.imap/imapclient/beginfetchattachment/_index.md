---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginFetchAttachment метод"
linktitle: "BeginFetchAttachment"
articleTitle: "BeginFetchAttachment"
second_title: "Aspose.Email for C++"
description: "Начинает загрузку вложения."
type: docs
weight: 190
url: /ru/cpp/aspose.email.clients.imap/imapclient/beginfetchattachment/
---

## BeginFetchAttachment (1 of 6) {#beginfetchattachment_1}

Начинает загрузку вложения.

**Returns:** Fetched attachment.

```cpp
BeginFetchAttachment(int32_t sequenceNumber, System::String attachmentName)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| attachmentName | Имя вложения |

---

## BeginFetchAttachment (2 of 6) {#beginfetchattachment_2}

Начинает загрузку вложения.

**Returns:** Fetched attachment.

```cpp
BeginFetchAttachment(int32_t sequenceNumber, System::String attachmentName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| attachmentName | Имя вложения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginFetchAttachment (3 of 6) {#beginfetchattachment_3}

Начинает загрузку вложения.

**Returns:** Fetched attachment.

```cpp
BeginFetchAttachment(int32_t sequenceNumber, System::String attachmentName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| attachmentName | Имя вложения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginFetchAttachment (4 of 6) {#beginfetchattachment_4}

Начинает загрузку вложения.

**Returns:** Fetched attachment.

```cpp
BeginFetchAttachment(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String attachmentName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| attachmentName | Имя вложения |

---

## BeginFetchAttachment (5 of 6) {#beginfetchattachment_5}

Начинает загрузку вложения.

**Returns:** Fetched attachment.

```cpp
BeginFetchAttachment(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String attachmentName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| attachmentName | Имя вложения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginFetchAttachment (6 of 6) {#beginfetchattachment_6}

Начинает загрузку вложения.

**Returns:** Fetched attachment.

```cpp
BeginFetchAttachment(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String attachmentName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| attachmentName | Имя вложения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

