---
title: "Aspose::Email::Clients::Pop3::Pop3Client::BeginFetchMessage метод"
linktitle: "BeginFetchMessage"
articleTitle: "BeginFetchMessage"
second_title: "Aspose.Email for C++"
description: "Начинает асинхронно выполнять операцию FetchMessage"
type: docs
weight: 40
url: /ru/cpp/aspose.email.clients.pop3/pop3client/beginfetchmessage/
---

## BeginFetchMessage (1 of 12) {#beginfetchmessage_1}

Начинает асинхронно выполнять операцию FetchMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |

---

## BeginFetchMessage (2 of 12) {#beginfetchmessage_2}

Начинает асинхронно выполнять операцию FetchMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(int32_t sequenceNumber, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginFetchMessage (3 of 12) {#beginfetchmessage_3}

Начинает асинхронно выполнять операцию FetchMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(int32_t sequenceNumber, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginFetchMessage (4 of 12) {#beginfetchmessage_4}

Начинает асинхронно выполнять операцию FetchMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |

---

## BeginFetchMessage (5 of 12) {#beginfetchmessage_5}

Начинает асинхронно выполнять операцию FetchMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginFetchMessage (6 of 12) {#beginfetchmessage_6}

Начинает асинхронно выполнять операцию FetchMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginFetchMessage (7 of 12) {#beginfetchmessage_7}

Начинает асинхронно выполнять операцию FetchMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |

---

## BeginFetchMessage (8 of 12) {#beginfetchmessage_8}

Начинает асинхронно выполнять операцию FetchMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginFetchMessage (9 of 12) {#beginfetchmessage_9}

Начинает асинхронно выполнять операцию FetchMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginFetchMessage (10 of 12) {#beginfetchmessage_10}

Начинает асинхронно выполнять операцию FetchMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |

---

## BeginFetchMessage (11 of 12) {#beginfetchmessage_11}

Начинает асинхронно выполнять операцию FetchMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::String uniqueId, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginFetchMessage (12 of 12) {#beginfetchmessage_12}

Начинает асинхронно выполнять операцию FetchMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::String uniqueId, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

