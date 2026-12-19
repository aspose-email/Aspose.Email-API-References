---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginFetchMessage метод"
linktitle: "BeginFetchMessage"
articleTitle: "BeginFetchMessage"
second_title: "Aspose.Email for C++"
description: "Начинает асинхронное получение сообщения."
type: docs
weight: 200
url: /ru/cpp/aspose.email.clients.imap/imapclient/beginfetchmessage/
---

## BeginFetchMessage (1 of 18) {#beginfetchmessage_1}

Начинает асинхронное получение сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |

---

## BeginFetchMessage (2 of 18) {#beginfetchmessage_2}

Начинает асинхронное получение сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(int32_t sequenceNumber, bool ignoreAttachment)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| ignoreAttachment | Значение, определяющее, должны ли вложения не загружаться. Если оно установлено в true, то загружаются только заголовки сообщения, тело сообщения и информация о вложениях. Содержимое вложений не загружается |

---

## BeginFetchMessage (3 of 18) {#beginfetchmessage_3}

Начинает асинхронное получение сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(int32_t sequenceNumber, bool ignoreAttachment, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| ignoreAttachment | Значение, определяющее, должны ли вложения не загружаться. Если оно установлено в true, то загружаются только заголовки сообщения, тело сообщения и информация о вложениях. Содержимое вложений не загружается |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginFetchMessage (4 of 18) {#beginfetchmessage_4}

Начинает асинхронное получение сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(int32_t sequenceNumber, bool ignoreAttachment, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| ignoreAttachment | Значение, определяющее, должны ли вложения не загружаться. Если оно установлено в true, то загружаются только заголовки сообщения, тело сообщения и информация о вложениях. Содержимое вложений не загружается |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginFetchMessage (5 of 18) {#beginfetchmessage_5}

Начинает асинхронное получение сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(int32_t sequenceNumber, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginFetchMessage (6 of 18) {#beginfetchmessage_6}

Начинает асинхронное получение сообщения.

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

## BeginFetchMessage (7 of 18) {#beginfetchmessage_7}

Начинает асинхронное получение сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |

---

## BeginFetchMessage (8 of 18) {#beginfetchmessage_8}

Начинает асинхронное получение сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, bool ignoreAttachment)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| ignoreAttachment | Значение, определяющее, должны ли вложения не загружаться. Если оно установлено в true, то загружаются только заголовки сообщения, тело сообщения и информация о вложениях. Содержимое вложений не загружается |

---

## BeginFetchMessage (9 of 18) {#beginfetchmessage_9}

Начинает асинхронное получение сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, bool ignoreAttachment, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| ignoreAttachment | Значение, определяющее, должны ли вложения не загружаться. Если оно установлено в true, то загружаются только заголовки сообщения, тело сообщения и информация о вложениях. Содержимое вложений не загружается |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginFetchMessage (10 of 18) {#beginfetchmessage_10}

Начинает асинхронное получение сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, bool ignoreAttachment, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| ignoreAttachment | Значение, определяющее, должны ли вложения не загружаться. Если оно установлено в true, то загружаются только заголовки сообщения, тело сообщения и информация о вложениях. Содержимое вложений не загружается |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginFetchMessage (11 of 18) {#beginfetchmessage_11}

Начинает асинхронное получение сообщения.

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

## BeginFetchMessage (12 of 18) {#beginfetchmessage_12}

Начинает асинхронное получение сообщения.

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

## BeginFetchMessage (13 of 18) {#beginfetchmessage_13}

Начинает асинхронное получение сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |

---

## BeginFetchMessage (14 of 18) {#beginfetchmessage_14}

Начинает асинхронное получение сообщения.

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

## BeginFetchMessage (15 of 18) {#beginfetchmessage_15}

Начинает асинхронное получение сообщения.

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

## BeginFetchMessage (16 of 18) {#beginfetchmessage_16}

Начинает асинхронное получение сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |

---

## BeginFetchMessage (17 of 18) {#beginfetchmessage_17}

Начинает асинхронное получение сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::String uniqueId, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginFetchMessage (18 of 18) {#beginfetchmessage_18}

Начинает асинхронное получение сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginFetchMessage(System::String uniqueId, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

