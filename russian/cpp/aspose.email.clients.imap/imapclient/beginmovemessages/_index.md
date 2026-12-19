---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginMoveMessages метод"
linktitle: "BeginMoveMessages"
articleTitle: "BeginMoveMessages"
second_title: "Aspose.Email for C++"
description: "Начинает асинхронное перемещение."
type: docs
weight: 370
url: /ru/cpp/aspose.email.clients.imap/imapclient/beginmovemessages/
---

## BeginMoveMessages (1 of 60) {#beginmovemessages_1}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(int32_t startSequence, int32_t endSequence, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginMoveMessages (2 of 60) {#beginmovemessages_2}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(int32_t startSequence, int32_t endSequence, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## BeginMoveMessages (3 of 60) {#beginmovemessages_3}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(int32_t startSequence, int32_t endSequence, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (4 of 60) {#beginmovemessages_4}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(int32_t startSequence, int32_t endSequence, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessages (5 of 60) {#beginmovemessages_5}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(int32_t startSequence, int32_t endSequence, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (6 of 60) {#beginmovemessages_6}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(int32_t startSequence, int32_t endSequence, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessages (7 of 60) {#beginmovemessages_7}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginMoveMessages (8 of 60) {#beginmovemessages_8}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## BeginMoveMessages (9 of 60) {#beginmovemessages_9}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (10 of 60) {#beginmovemessages_10}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessages (11 of 60) {#beginmovemessages_11}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (12 of 60) {#beginmovemessages_12}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessages (13 of 60) {#beginmovemessages_13}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginMoveMessages (14 of 60) {#beginmovemessages_14}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## BeginMoveMessages (15 of 60) {#beginmovemessages_15}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (16 of 60) {#beginmovemessages_16}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessages (17 of 60) {#beginmovemessages_17}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (18 of 60) {#beginmovemessages_18}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessages (19 of 60) {#beginmovemessages_19}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginMoveMessages (20 of 60) {#beginmovemessages_20}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## BeginMoveMessages (21 of 60) {#beginmovemessages_21}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (22 of 60) {#beginmovemessages_22}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessages (23 of 60) {#beginmovemessages_23}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (24 of 60) {#beginmovemessages_24}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessages (25 of 60) {#beginmovemessages_25}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginMoveMessages (26 of 60) {#beginmovemessages_26}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## BeginMoveMessages (27 of 60) {#beginmovemessages_27}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (28 of 60) {#beginmovemessages_28}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessages (29 of 60) {#beginmovemessages_29}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (30 of 60) {#beginmovemessages_30}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessages (31 of 60) {#beginmovemessages_31}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginMoveMessages (32 of 60) {#beginmovemessages_32}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## BeginMoveMessages (33 of 60) {#beginmovemessages_33}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (34 of 60) {#beginmovemessages_34}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessages (35 of 60) {#beginmovemessages_35}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (36 of 60) {#beginmovemessages_36}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessages (37 of 60) {#beginmovemessages_37}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginMoveMessages (38 of 60) {#beginmovemessages_38}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## BeginMoveMessages (39 of 60) {#beginmovemessages_39}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (40 of 60) {#beginmovemessages_40}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessages (41 of 60) {#beginmovemessages_41}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (42 of 60) {#beginmovemessages_42}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessages (43 of 60) {#beginmovemessages_43}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginMoveMessages (44 of 60) {#beginmovemessages_44}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## BeginMoveMessages (45 of 60) {#beginmovemessages_45}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (46 of 60) {#beginmovemessages_46}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessages (47 of 60) {#beginmovemessages_47}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (48 of 60) {#beginmovemessages_48}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessages (49 of 60) {#beginmovemessages_49}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginMoveMessages (50 of 60) {#beginmovemessages_50}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## BeginMoveMessages (51 of 60) {#beginmovemessages_51}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (52 of 60) {#beginmovemessages_52}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessages (53 of 60) {#beginmovemessages_53}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (54 of 60) {#beginmovemessages_54}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessages (55 of 60) {#beginmovemessages_55}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::String startUid, System::String endUid, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginMoveMessages (56 of 60) {#beginmovemessages_56}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::String startUid, System::String endUid, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## BeginMoveMessages (57 of 60) {#beginmovemessages_57}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::String startUid, System::String endUid, System::String folderName, bool commitDeletions, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (58 of 60) {#beginmovemessages_58}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::String startUid, System::String endUid, System::String folderName, bool commitDeletions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginMoveMessages (59 of 60) {#beginmovemessages_59}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::String startUid, System::String endUid, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginMoveMessages (60 of 60) {#beginmovemessages_60}

Начинает асинхронное перемещение.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveMessages(System::String startUid, System::String endUid, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

