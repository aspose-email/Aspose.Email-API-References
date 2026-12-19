---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginCopyMessages метод"
linktitle: "BeginCopyMessages"
articleTitle: "BeginCopyMessages"
second_title: "Aspose.Email for C++"
description: "Начинает операцию копирования асинхронно."
type: docs
weight: 130
url: /ru/cpp/aspose.email.clients.imap/imapclient/begincopymessages/
---

## BeginCopyMessages (1 of 30) {#begincopymessages_1}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(int32_t startSequence, int32_t endSequence, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginCopyMessages (2 of 30) {#begincopymessages_2}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(int32_t startSequence, int32_t endSequence, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginCopyMessages (3 of 30) {#begincopymessages_3}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(int32_t startSequence, int32_t endSequence, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginCopyMessages (4 of 30) {#begincopymessages_4}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginCopyMessages (5 of 30) {#begincopymessages_5}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginCopyMessages (6 of 30) {#begincopymessages_6}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginCopyMessages (7 of 30) {#begincopymessages_7}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginCopyMessages (8 of 30) {#begincopymessages_8}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginCopyMessages (9 of 30) {#begincopymessages_9}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginCopyMessages (10 of 30) {#begincopymessages_10}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginCopyMessages (11 of 30) {#begincopymessages_11}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginCopyMessages (12 of 30) {#begincopymessages_12}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginCopyMessages (13 of 30) {#begincopymessages_13}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginCopyMessages (14 of 30) {#begincopymessages_14}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginCopyMessages (15 of 30) {#begincopymessages_15}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginCopyMessages (16 of 30) {#begincopymessages_16}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginCopyMessages (17 of 30) {#begincopymessages_17}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginCopyMessages (18 of 30) {#begincopymessages_18}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginCopyMessages (19 of 30) {#begincopymessages_19}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginCopyMessages (20 of 30) {#begincopymessages_20}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginCopyMessages (21 of 30) {#begincopymessages_21}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginCopyMessages (22 of 30) {#begincopymessages_22}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginCopyMessages (23 of 30) {#begincopymessages_23}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginCopyMessages (24 of 30) {#begincopymessages_24}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginCopyMessages (25 of 30) {#begincopymessages_25}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginCopyMessages (26 of 30) {#begincopymessages_26}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginCopyMessages (27 of 30) {#begincopymessages_27}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginCopyMessages (28 of 30) {#begincopymessages_28}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::String startUid, System::String endUid, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## BeginCopyMessages (29 of 30) {#begincopymessages_29}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::String startUid, System::String endUid, System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginCopyMessages (30 of 30) {#begincopymessages_30}

Начинает операцию копирования асинхронно.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessages(System::String startUid, System::String endUid, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

