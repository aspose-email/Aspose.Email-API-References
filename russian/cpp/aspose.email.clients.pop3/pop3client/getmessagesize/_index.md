---
title: "Aspose::Email::Clients::Pop3::Pop3Client::GetMessageSize метод"
linktitle: "GetMessageSize"
articleTitle: "GetMessageSize"
second_title: "Aspose.Email for C++"
description: "Получает размер сообщения"
type: docs
weight: 510
url: /ru/cpp/aspose.email.clients.pop3/pop3client/getmessagesize/
---

## GetMessageSize (1 of 4) {#getmessagesize_1}

Получает размер сообщения

**Returns:** size of the message in bytes

```cpp
GetMessageSize(int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |

---

## GetMessageSize (2 of 4) {#getmessagesize_2}

Получает размер сообщения

**Returns:** size of the message in bytes

```cpp
GetMessageSize(System::SharedPtr < IConnection > connection, int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |

---

## GetMessageSize (3 of 4) {#getmessagesize_3}

Получает размер сообщения

**Returns:** size of the message in bytes

```cpp
GetMessageSize(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |

---

## GetMessageSize (4 of 4) {#getmessagesize_4}

Получает размер сообщения

**Returns:** size of the message in bytes

```cpp
GetMessageSize(System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |

