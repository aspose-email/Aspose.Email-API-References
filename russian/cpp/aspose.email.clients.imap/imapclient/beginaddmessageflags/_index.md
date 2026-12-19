---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginAddMessageFlags метод"
linktitle: "BeginAddMessageFlags"
articleTitle: "BeginAddMessageFlags"
second_title: "Aspose.Email for C++"
description: "Добавляет флаги к сообщению асинхронно"
type: docs
weight: 50
url: /ru/cpp/aspose.email.clients.imap/imapclient/beginaddmessageflags/
---

## BeginAddMessageFlags (1 of 84) {#beginaddmessageflags_1}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |

---

## BeginAddMessageFlags (2 of 84) {#beginaddmessageflags_2}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (3 of 84) {#beginaddmessageflags_3}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (4 of 84) {#beginaddmessageflags_4}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAddMessageFlags (5 of 84) {#beginaddmessageflags_5}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (6 of 84) {#beginaddmessageflags_6}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAddMessageFlags (7 of 84) {#beginaddmessageflags_7}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |

---

## BeginAddMessageFlags (8 of 84) {#beginaddmessageflags_8}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (9 of 84) {#beginaddmessageflags_9}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (10 of 84) {#beginaddmessageflags_10}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (11 of 84) {#beginaddmessageflags_11}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (12 of 84) {#beginaddmessageflags_12}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAddMessageFlags (13 of 84) {#beginaddmessageflags_13}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |

---

## BeginAddMessageFlags (14 of 84) {#beginaddmessageflags_14}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (15 of 84) {#beginaddmessageflags_15}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (16 of 84) {#beginaddmessageflags_16}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (17 of 84) {#beginaddmessageflags_17}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (18 of 84) {#beginaddmessageflags_18}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAddMessageFlags (19 of 84) {#beginaddmessageflags_19}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |

---

## BeginAddMessageFlags (20 of 84) {#beginaddmessageflags_20}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (21 of 84) {#beginaddmessageflags_21}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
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

## BeginAddMessageFlags (22 of 84) {#beginaddmessageflags_22}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (23 of 84) {#beginaddmessageflags_23}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (24 of 84) {#beginaddmessageflags_24}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (25 of 84) {#beginaddmessageflags_25}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |

---

## BeginAddMessageFlags (26 of 84) {#beginaddmessageflags_26}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (27 of 84) {#beginaddmessageflags_27}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (28 of 84) {#beginaddmessageflags_28}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (29 of 84) {#beginaddmessageflags_29}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (30 of 84) {#beginaddmessageflags_30}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAddMessageFlags (31 of 84) {#beginaddmessageflags_31}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |

---

## BeginAddMessageFlags (32 of 84) {#beginaddmessageflags_32}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (33 of 84) {#beginaddmessageflags_33}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (34 of 84) {#beginaddmessageflags_34}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (35 of 84) {#beginaddmessageflags_35}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (36 of 84) {#beginaddmessageflags_36}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAddMessageFlags (37 of 84) {#beginaddmessageflags_37}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |

---

## BeginAddMessageFlags (38 of 84) {#beginaddmessageflags_38}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (39 of 84) {#beginaddmessageflags_39}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (40 of 84) {#beginaddmessageflags_40}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (41 of 84) {#beginaddmessageflags_41}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (42 of 84) {#beginaddmessageflags_42}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAddMessageFlags (43 of 84) {#beginaddmessageflags_43}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |

---

## BeginAddMessageFlags (44 of 84) {#beginaddmessageflags_44}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (45 of 84) {#beginaddmessageflags_45}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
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

## BeginAddMessageFlags (46 of 84) {#beginaddmessageflags_46}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (47 of 84) {#beginaddmessageflags_47}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (48 of 84) {#beginaddmessageflags_48}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (49 of 84) {#beginaddmessageflags_49}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |

---

## BeginAddMessageFlags (50 of 84) {#beginaddmessageflags_50}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (51 of 84) {#beginaddmessageflags_51}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (52 of 84) {#beginaddmessageflags_52}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (53 of 84) {#beginaddmessageflags_53}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (54 of 84) {#beginaddmessageflags_54}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAddMessageFlags (55 of 84) {#beginaddmessageflags_55}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |

---

## BeginAddMessageFlags (56 of 84) {#beginaddmessageflags_56}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (57 of 84) {#beginaddmessageflags_57}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (58 of 84) {#beginaddmessageflags_58}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAddMessageFlags (59 of 84) {#beginaddmessageflags_59}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (60 of 84) {#beginaddmessageflags_60}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAddMessageFlags (61 of 84) {#beginaddmessageflags_61}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |

---

## BeginAddMessageFlags (62 of 84) {#beginaddmessageflags_62}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (63 of 84) {#beginaddmessageflags_63}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (64 of 84) {#beginaddmessageflags_64}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAddMessageFlags (65 of 84) {#beginaddmessageflags_65}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (66 of 84) {#beginaddmessageflags_66}

Добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAddMessageFlags (67 of 84) {#beginaddmessageflags_67}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |

---

## BeginAddMessageFlags (68 of 84) {#beginaddmessageflags_68}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (69 of 84) {#beginaddmessageflags_69}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (70 of 84) {#beginaddmessageflags_70}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAddMessageFlags (71 of 84) {#beginaddmessageflags_71}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (72 of 84) {#beginaddmessageflags_72}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAddMessageFlags (73 of 84) {#beginaddmessageflags_73}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |

---

## BeginAddMessageFlags (74 of 84) {#beginaddmessageflags_74}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (75 of 84) {#beginaddmessageflags_75}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (76 of 84) {#beginaddmessageflags_76}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginAddMessageFlags (77 of 84) {#beginaddmessageflags_77}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (78 of 84) {#beginaddmessageflags_78}

Асинхронно добавляет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAddMessageFlags (79 of 84) {#beginaddmessageflags_79}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |

---

## BeginAddMessageFlags (80 of 84) {#beginaddmessageflags_80}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginAddMessageFlags (81 of 84) {#beginaddmessageflags_81}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (82 of 84) {#beginaddmessageflags_82}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginAddMessageFlags (83 of 84) {#beginaddmessageflags_83}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginAddMessageFlags (84 of 84) {#beginaddmessageflags_84}

Добавляет флаги к сообщению асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginAddMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

