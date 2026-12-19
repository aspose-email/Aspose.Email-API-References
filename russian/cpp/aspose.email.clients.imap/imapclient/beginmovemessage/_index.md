---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginMoveMessage метод"
linktitle: "BeginMoveMessage"
articleTitle: "BeginMoveMessage"
second_title: "Aspose.Email for C++"
description: "Начинает асинхронное перемещение."
type: docs
weight: 360
url: /ru/cpp/aspose.email.clients.imap/imapclient/beginmovemessage/
---

## BeginMoveMessage (1 of 24) {#beginmovemessage_1}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(int32_t sequenceNumber, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginMoveMessage (2 of 24) {#beginmovemessage_2}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(int32_t sequenceNumber, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## BeginMoveMessage (3 of 24) {#beginmovemessage_3}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(int32_t sequenceNumber, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessage (4 of 24) {#beginmovemessage_4}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(int32_t sequenceNumber, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessage (5 of 24) {#beginmovemessage_5}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(int32_t sequenceNumber, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessage (6 of 24) {#beginmovemessage_6}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(int32_t sequenceNumber, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessage (7 of 24) {#beginmovemessage_7}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginMoveMessage (8 of 24) {#beginmovemessage_8}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## BeginMoveMessage (9 of 24) {#beginmovemessage_9}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessage (10 of 24) {#beginmovemessage_10}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessage (11 of 24) {#beginmovemessage_11}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessage (12 of 24) {#beginmovemessage_12}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessage (13 of 24) {#beginmovemessage_13}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginMoveMessage (14 of 24) {#beginmovemessage_14}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## BeginMoveMessage (15 of 24) {#beginmovemessage_15}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessage (16 of 24) {#beginmovemessage_16}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessage (17 of 24) {#beginmovemessage_17}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessage (18 of 24) {#beginmovemessage_18}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessage (19 of 24) {#beginmovemessage_19}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::String uniqueId, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginMoveMessage (20 of 24) {#beginmovemessage_20}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::String uniqueId, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## BeginMoveMessage (21 of 24) {#beginmovemessage_21}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::String uniqueId, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessage (22 of 24) {#beginmovemessage_22}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::String uniqueId, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessage (23 of 24) {#beginmovemessage_23}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::String uniqueId, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessage (24 of 24) {#beginmovemessage_24}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessage(System::String uniqueId, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

