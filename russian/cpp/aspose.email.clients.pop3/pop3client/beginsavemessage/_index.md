---
title: "Aspose::Email::Clients::Pop3::Pop3Client::BeginSaveMessage метод"
linktitle: "BeginSaveMessage"
articleTitle: "BeginSaveMessage"
second_title: "Aspose.Email for C++"
description: "Начинает асинхронно выполнять операцию SaveMessage"
type: docs
weight: 160
url: /ru/cpp/aspose.email.clients.pop3/pop3client/beginsavemessage/
---

## BeginSaveMessage (1 of 12) {#beginsavemessage_1}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > outputStream)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| outputStream | Поток, в котором будет сохранено сообщение |

---

## BeginSaveMessage (2 of 12) {#beginsavemessage_2}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > outputStream, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| outputStream | Поток, в котором будет сохранено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSaveMessage (3 of 12) {#beginsavemessage_3}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > outputStream, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| outputStream | Поток, в котором будет сохранено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSaveMessage (4 of 12) {#beginsavemessage_4}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > outputStream)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| outputStream | Поток, в котором будет сохранено сообщение |

---

## BeginSaveMessage (5 of 12) {#beginsavemessage_5}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > outputStream, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| outputStream | Поток, в котором будет сохранено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSaveMessage (6 of 12) {#beginsavemessage_6}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > outputStream, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| outputStream | Поток, в котором будет сохранено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSaveMessage (7 of 12) {#beginsavemessage_7}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::IO::Stream > outputStream)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| outputStream | Поток, в котором будет сохранено сообщение |

---

## BeginSaveMessage (8 of 12) {#beginsavemessage_8}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::IO::Stream > outputStream, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| outputStream | Поток, в котором будет сохранено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSaveMessage (9 of 12) {#beginsavemessage_9}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::IO::Stream > outputStream, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| outputStream | Поток, в котором будет сохранено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSaveMessage (10 of 12) {#beginsavemessage_10}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::String uniqueId, System::SharedPtr < System::IO::Stream > outputStream)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| outputStream | Поток, в котором будет сохранено сообщение |

---

## BeginSaveMessage (11 of 12) {#beginsavemessage_11}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::String uniqueId, System::SharedPtr < System::IO::Stream > outputStream, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| outputStream | Поток, в котором будет сохранено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSaveMessage (12 of 12) {#beginsavemessage_12}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::String uniqueId, System::SharedPtr < System::IO::Stream > outputStream, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| outputStream | Поток, в котором будет сохранено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

