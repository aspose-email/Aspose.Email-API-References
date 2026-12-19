---
title: "Aspose::Email::Clients::Pop3::Pop3Client::FetchMessage метод"
linktitle: "FetchMessage"
articleTitle: "FetchMessage"
second_title: "Aspose.Email for C++"
description: "Получает сообщение"
type: docs
weight: 400
url: /ru/cpp/aspose.email.clients.pop3/pop3client/fetchmessage/
---

## FetchMessage (1 of 4) {#fetchmessage_1}

Получает сообщение

**Returns:** MailMessage that represents e-mail message

```cpp
FetchMessage(int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |

---

## FetchMessage (2 of 4) {#fetchmessage_2}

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

## FetchMessage (3 of 4) {#fetchmessage_3}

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

## FetchMessage (4 of 4) {#fetchmessage_4}

Получает сообщение

**Returns:** MailMessage that represents e-mail message

```cpp
FetchMessage(System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |

