---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginRemoveMessageFlags метод"
linktitle: "BeginRemoveMessageFlags"
articleTitle: "BeginRemoveMessageFlags"
second_title: "Aspose.Email for C++"
description: "Асинхронно удаляет флаги сообщения"
type: docs
weight: 390
url: /ru/cpp/aspose.email.clients.imap/imapclient/beginremovemessageflags/
---

## BeginRemoveMessageFlags (1 of 84) {#beginremovemessageflags_1}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |

---

## BeginRemoveMessageFlags (2 of 84) {#beginremovemessageflags_2}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (3 of 84) {#beginremovemessageflags_3}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (4 of 84) {#beginremovemessageflags_4}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (5 of 84) {#beginremovemessageflags_5}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (6 of 84) {#beginremovemessageflags_6}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (7 of 84) {#beginremovemessageflags_7}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |

---

## BeginRemoveMessageFlags (8 of 84) {#beginremovemessageflags_8}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (9 of 84) {#beginremovemessageflags_9}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (10 of 84) {#beginremovemessageflags_10}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (11 of 84) {#beginremovemessageflags_11}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (12 of 84) {#beginremovemessageflags_12}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (13 of 84) {#beginremovemessageflags_13}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |

---

## BeginRemoveMessageFlags (14 of 84) {#beginremovemessageflags_14}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (15 of 84) {#beginremovemessageflags_15}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (16 of 84) {#beginremovemessageflags_16}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (17 of 84) {#beginremovemessageflags_17}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (18 of 84) {#beginremovemessageflags_18}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (19 of 84) {#beginremovemessageflags_19}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |

---

## BeginRemoveMessageFlags (20 of 84) {#beginremovemessageflags_20}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (21 of 84) {#beginremovemessageflags_21}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (22 of 84) {#beginremovemessageflags_22}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (23 of 84) {#beginremovemessageflags_23}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (24 of 84) {#beginremovemessageflags_24}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (25 of 84) {#beginremovemessageflags_25}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |

---

## BeginRemoveMessageFlags (26 of 84) {#beginremovemessageflags_26}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (27 of 84) {#beginremovemessageflags_27}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (28 of 84) {#beginremovemessageflags_28}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (29 of 84) {#beginremovemessageflags_29}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (30 of 84) {#beginremovemessageflags_30}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (31 of 84) {#beginremovemessageflags_31}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |

---

## BeginRemoveMessageFlags (32 of 84) {#beginremovemessageflags_32}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (33 of 84) {#beginremovemessageflags_33}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (34 of 84) {#beginremovemessageflags_34}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (35 of 84) {#beginremovemessageflags_35}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (36 of 84) {#beginremovemessageflags_36}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (37 of 84) {#beginremovemessageflags_37}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |

---

## BeginRemoveMessageFlags (38 of 84) {#beginremovemessageflags_38}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (39 of 84) {#beginremovemessageflags_39}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (40 of 84) {#beginremovemessageflags_40}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (41 of 84) {#beginremovemessageflags_41}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (42 of 84) {#beginremovemessageflags_42}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (43 of 84) {#beginremovemessageflags_43}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |

---

## BeginRemoveMessageFlags (44 of 84) {#beginremovemessageflags_44}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (45 of 84) {#beginremovemessageflags_45}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (46 of 84) {#beginremovemessageflags_46}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (47 of 84) {#beginremovemessageflags_47}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (48 of 84) {#beginremovemessageflags_48}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (49 of 84) {#beginremovemessageflags_49}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |

---

## BeginRemoveMessageFlags (50 of 84) {#beginremovemessageflags_50}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (51 of 84) {#beginremovemessageflags_51}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (52 of 84) {#beginremovemessageflags_52}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (53 of 84) {#beginremovemessageflags_53}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (54 of 84) {#beginremovemessageflags_54}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (55 of 84) {#beginremovemessageflags_55}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |

---

## BeginRemoveMessageFlags (56 of 84) {#beginremovemessageflags_56}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (57 of 84) {#beginremovemessageflags_57}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (58 of 84) {#beginremovemessageflags_58}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (59 of 84) {#beginremovemessageflags_59}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (60 of 84) {#beginremovemessageflags_60}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (61 of 84) {#beginremovemessageflags_61}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |

---

## BeginRemoveMessageFlags (62 of 84) {#beginremovemessageflags_62}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (63 of 84) {#beginremovemessageflags_63}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (64 of 84) {#beginremovemessageflags_64}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (65 of 84) {#beginremovemessageflags_65}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (66 of 84) {#beginremovemessageflags_66}

Удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (67 of 84) {#beginremovemessageflags_67}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |

---

## BeginRemoveMessageFlags (68 of 84) {#beginremovemessageflags_68}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (69 of 84) {#beginremovemessageflags_69}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (70 of 84) {#beginremovemessageflags_70}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (71 of 84) {#beginremovemessageflags_71}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (72 of 84) {#beginremovemessageflags_72}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (73 of 84) {#beginremovemessageflags_73}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |

---

## BeginRemoveMessageFlags (74 of 84) {#beginremovemessageflags_74}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (75 of 84) {#beginremovemessageflags_75}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (76 of 84) {#beginremovemessageflags_76}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (77 of 84) {#beginremovemessageflags_77}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (78 of 84) {#beginremovemessageflags_78}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (79 of 84) {#beginremovemessageflags_79}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |

---

## BeginRemoveMessageFlags (80 of 84) {#beginremovemessageflags_80}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginRemoveMessageFlags (81 of 84) {#beginremovemessageflags_81}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (82 of 84) {#beginremovemessageflags_82}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginRemoveMessageFlags (83 of 84) {#beginremovemessageflags_83}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginRemoveMessageFlags (84 of 84) {#beginremovemessageflags_84}

Асинхронно удаляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginRemoveMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

