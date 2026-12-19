---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginSaveMessage метод"
linktitle: "BeginSaveMessage"
articleTitle: "BeginSaveMessage"
second_title: "Aspose.Email for C++"
description: "Начинает асинхронно выполнять операцию SaveMessage"
type: docs
weight: 430
url: /ru/cpp/aspose.email.clients.imap/imapclient/beginsavemessage/
---

## BeginSaveMessage (1 of 24) {#beginsavemessage_1}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > resultStream)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| resultStream | Поток, который получит сообщение |

---

## BeginSaveMessage (2 of 24) {#beginsavemessage_2}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > resultStream, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| resultStream | Поток, который получит сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSaveMessage (3 of 24) {#beginsavemessage_3}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > resultStream, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| resultStream | Поток, который получит сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSaveMessage (4 of 24) {#beginsavemessage_4}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(int32_t sequenceNumber, System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| fileName | Путь к локальному файлу. Это не может быть каталогом |

---

## BeginSaveMessage (5 of 24) {#beginsavemessage_5}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(int32_t sequenceNumber, System::String fileName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| fileName | Путь к локальному файлу. Это не может быть каталогом |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSaveMessage (6 of 24) {#beginsavemessage_6}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(int32_t sequenceNumber, System::String fileName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| fileName | Путь к локальному файлу. Это не может быть каталогом |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSaveMessage (7 of 24) {#beginsavemessage_7}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > resultStream)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| resultStream | Поток, который получит сообщение |

---

## BeginSaveMessage (8 of 24) {#beginsavemessage_8}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > resultStream, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| resultStream | Поток, который получит сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSaveMessage (9 of 24) {#beginsavemessage_9}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > resultStream, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| resultStream | Поток, который получит сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSaveMessage (10 of 24) {#beginsavemessage_10}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| fileName | Путь к локальному файлу. Это не может быть каталогом |

---

## BeginSaveMessage (11 of 24) {#beginsavemessage_11}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String fileName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| fileName | Путь к локальному файлу. Это не может быть каталогом |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSaveMessage (12 of 24) {#beginsavemessage_12}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String fileName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| fileName | Путь к локальному файлу. Это не может быть каталогом |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSaveMessage (13 of 24) {#beginsavemessage_13}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::IO::Stream > resultStream)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| resultStream | Поток, который получит сообщение |

---

## BeginSaveMessage (14 of 24) {#beginsavemessage_14}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::IO::Stream > resultStream, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| resultStream | Поток, который получит сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSaveMessage (15 of 24) {#beginsavemessage_15}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::IO::Stream > resultStream, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| resultStream | Поток, который получит сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSaveMessage (16 of 24) {#beginsavemessage_16}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| fileName | Путь к локальному файлу. Это не может быть каталогом |

---

## BeginSaveMessage (17 of 24) {#beginsavemessage_17}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String fileName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| fileName | Путь к локальному файлу. Это не может быть каталогом |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSaveMessage (18 of 24) {#beginsavemessage_18}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String fileName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| fileName | Путь к локальному файлу. Это не может быть каталогом |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSaveMessage (19 of 24) {#beginsavemessage_19}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::String uniqueId, System::SharedPtr < System::IO::Stream > resultStream)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| resultStream | Поток, который получит сообщение |

---

## BeginSaveMessage (20 of 24) {#beginsavemessage_20}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::String uniqueId, System::SharedPtr < System::IO::Stream > resultStream, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| resultStream | Поток, который получит сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSaveMessage (21 of 24) {#beginsavemessage_21}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::String uniqueId, System::SharedPtr < System::IO::Stream > resultStream, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| resultStream | Поток, который получит сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginSaveMessage (22 of 24) {#beginsavemessage_22}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::String uniqueId, System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| fileName | Путь к локальному файлу. Это не может быть каталогом |

---

## BeginSaveMessage (23 of 24) {#beginsavemessage_23}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::String uniqueId, System::String fileName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| fileName | Путь к локальному файлу. Это не может быть каталогом |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginSaveMessage (24 of 24) {#beginsavemessage_24}

Начинает асинхронно выполнять операцию SaveMessage

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::String uniqueId, System::String fileName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| fileName | Путь к локальному файлу. Это не может быть каталогом |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

