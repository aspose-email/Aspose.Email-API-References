---
title: "Aspose::Email::Clients::Pop3::Pop3Client::GetMessageHeaders метод"
linktitle: "GetMessageHeaders"
articleTitle: "GetMessageHeaders"
second_title: "Aspose.Email for C++"
description: "Получает заголовки сообщения"
type: docs
weight: 490
url: /ru/cpp/aspose.email.clients.pop3/pop3client/getmessageheaders/
---

## GetMessageHeaders (1 of 4) {#getmessageheaders_1}

Получает заголовки сообщения

**Returns:** HeaderCollection that represents collection of the headers

```cpp
GetMessageHeaders(int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |

---

## GetMessageHeaders (2 of 4) {#getmessageheaders_2}

Получает заголовки сообщения

**Returns:** HeaderCollection that represents collection of the headers

```cpp
GetMessageHeaders(System::SharedPtr < IConnection > connection, int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |

---

## GetMessageHeaders (3 of 4) {#getmessageheaders_3}

Получает заголовки сообщения

**Returns:** HeaderCollection that represents collection of the headers

```cpp
GetMessageHeaders(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |

---

## GetMessageHeaders (4 of 4) {#getmessageheaders_4}

Получает заголовки сообщения

**Returns:** HeaderCollection that represents collection of the headers

```cpp
GetMessageHeaders(System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |

