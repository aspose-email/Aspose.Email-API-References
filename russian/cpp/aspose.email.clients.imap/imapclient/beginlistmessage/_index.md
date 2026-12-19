---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginListMessage метод"
linktitle: "BeginListMessage"
articleTitle: "BeginListMessage"
second_title: "Aspose.Email for C++"
description: "Начинает получение информации о сообщении."
type: docs
weight: 300
url: /ru/cpp/aspose.email.clients.imap/imapclient/beginlistmessage/
---

## BeginListMessage (1 of 24) {#beginlistmessage_1}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |

---

## BeginListMessage (2 of 24) {#beginlistmessage_2}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(int32_t sequenceNumber, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessage (3 of 24) {#beginlistmessage_3}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(int32_t sequenceNumber, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessage (4 of 24) {#beginlistmessage_4}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(int32_t sequenceNumber, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |

---

## BeginListMessage (5 of 24) {#beginlistmessage_5}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(int32_t sequenceNumber, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessage (6 of 24) {#beginlistmessage_6}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(int32_t sequenceNumber, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessage (7 of 24) {#beginlistmessage_7}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |

---

## BeginListMessage (8 of 24) {#beginlistmessage_8}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessage (9 of 24) {#beginlistmessage_9}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessage (10 of 24) {#beginlistmessage_10}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |

---

## BeginListMessage (11 of 24) {#beginlistmessage_11}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessage (12 of 24) {#beginlistmessage_12}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessage (13 of 24) {#beginlistmessage_13}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |

---

## BeginListMessage (14 of 24) {#beginlistmessage_14}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessage (15 of 24) {#beginlistmessage_15}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessage (16 of 24) {#beginlistmessage_16}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |

---

## BeginListMessage (17 of 24) {#beginlistmessage_17}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessage (18 of 24) {#beginlistmessage_18}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessage (19 of 24) {#beginlistmessage_19}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |

---

## BeginListMessage (20 of 24) {#beginlistmessage_20}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::String uniqueId, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessage (21 of 24) {#beginlistmessage_21}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::String uniqueId, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessage (22 of 24) {#beginlistmessage_22}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::String uniqueId, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |

---

## BeginListMessage (23 of 24) {#beginlistmessage_23}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::String uniqueId, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessage (24 of 24) {#beginlistmessage_24}

Начинает получение информации о сообщении.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessage(System::String uniqueId, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

