---
title: "Aspose::Email::Clients::Pop3::Pop3Client::BeginGetMessageUniqueId метод"
linktitle: "BeginGetMessageUniqueId"
articleTitle: "BeginGetMessageUniqueId"
second_title: "Aspose.Email for C++"
description: "Начинает получать уникальный идентификатор сообщения"
type: docs
weight: 120
url: /ru/cpp/aspose.email.clients.pop3/pop3client/begingetmessageuniqueid/
---

## BeginGetMessageUniqueId (1 of 6) {#begingetmessageuniqueid_1}

Начинает получать уникальный идентификатор сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetMessageUniqueId(int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |

---

## BeginGetMessageUniqueId (2 of 6) {#begingetmessageuniqueid_2}

Начинает получать уникальный идентификатор сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetMessageUniqueId(int32_t sequenceNumber, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginGetMessageUniqueId (3 of 6) {#begingetmessageuniqueid_3}

Начинает получать уникальный идентификатор сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetMessageUniqueId(int32_t sequenceNumber, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginGetMessageUniqueId (4 of 6) {#begingetmessageuniqueid_4}

Начинает получать уникальный идентификатор сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetMessageUniqueId(System::SharedPtr < IConnection > connection, int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |

---

## BeginGetMessageUniqueId (5 of 6) {#begingetmessageuniqueid_5}

Начинает получать уникальный идентификатор сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetMessageUniqueId(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginGetMessageUniqueId (6 of 6) {#begingetmessageuniqueid_6}

Начинает получать уникальный идентификатор сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetMessageUniqueId(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

