---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginChangeMessageFlags метод"
linktitle: "BeginChangeMessageFlags"
articleTitle: "BeginChangeMessageFlags"
second_title: "Aspose.Email for C++"
description: "Изменяет флаги сообщения"
type: docs
weight: 90
url: /ru/cpp/aspose.email.clients.imap/imapclient/beginchangemessageflags/
---

## BeginChangeMessageFlags (1 of 84) {#beginchangemessageflags_1}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Значение флага |

---

## BeginChangeMessageFlags (2 of 84) {#beginchangemessageflags_2}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (3 of 84) {#beginchangemessageflags_3}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (4 of 84) {#beginchangemessageflags_4}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginChangeMessageFlags (5 of 84) {#beginchangemessageflags_5}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (6 of 84) {#beginchangemessageflags_6}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginChangeMessageFlags (7 of 84) {#beginchangemessageflags_7}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |

---

## BeginChangeMessageFlags (8 of 84) {#beginchangemessageflags_8}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (9 of 84) {#beginchangemessageflags_9}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (10 of 84) {#beginchangemessageflags_10}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginChangeMessageFlags (11 of 84) {#beginchangemessageflags_11}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (12 of 84) {#beginchangemessageflags_12}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginChangeMessageFlags (13 of 84) {#beginchangemessageflags_13}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Значение флага |

---

## BeginChangeMessageFlags (14 of 84) {#beginchangemessageflags_14}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (15 of 84) {#beginchangemessageflags_15}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (16 of 84) {#beginchangemessageflags_16}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginChangeMessageFlags (17 of 84) {#beginchangemessageflags_17}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (18 of 84) {#beginchangemessageflags_18}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginChangeMessageFlags (19 of 84) {#beginchangemessageflags_19}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |

---

## BeginChangeMessageFlags (20 of 84) {#beginchangemessageflags_20}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (21 of 84) {#beginchangemessageflags_21}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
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

## BeginChangeMessageFlags (22 of 84) {#beginchangemessageflags_22}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginChangeMessageFlags (23 of 84) {#beginchangemessageflags_23}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (24 of 84) {#beginchangemessageflags_24}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginChangeMessageFlags (25 of 84) {#beginchangemessageflags_25}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |

---

## BeginChangeMessageFlags (26 of 84) {#beginchangemessageflags_26}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (27 of 84) {#beginchangemessageflags_27}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (28 of 84) {#beginchangemessageflags_28}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginChangeMessageFlags (29 of 84) {#beginchangemessageflags_29}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (30 of 84) {#beginchangemessageflags_30}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginChangeMessageFlags (31 of 84) {#beginchangemessageflags_31}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |

---

## BeginChangeMessageFlags (32 of 84) {#beginchangemessageflags_32}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (33 of 84) {#beginchangemessageflags_33}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (34 of 84) {#beginchangemessageflags_34}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginChangeMessageFlags (35 of 84) {#beginchangemessageflags_35}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (36 of 84) {#beginchangemessageflags_36}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginChangeMessageFlags (37 of 84) {#beginchangemessageflags_37}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |

---

## BeginChangeMessageFlags (38 of 84) {#beginchangemessageflags_38}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (39 of 84) {#beginchangemessageflags_39}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (40 of 84) {#beginchangemessageflags_40}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginChangeMessageFlags (41 of 84) {#beginchangemessageflags_41}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (42 of 84) {#beginchangemessageflags_42}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginChangeMessageFlags (43 of 84) {#beginchangemessageflags_43}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |

---

## BeginChangeMessageFlags (44 of 84) {#beginchangemessageflags_44}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (45 of 84) {#beginchangemessageflags_45}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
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

## BeginChangeMessageFlags (46 of 84) {#beginchangemessageflags_46}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginChangeMessageFlags (47 of 84) {#beginchangemessageflags_47}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (48 of 84) {#beginchangemessageflags_48}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginChangeMessageFlags (49 of 84) {#beginchangemessageflags_49}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Значение флага |

---

## BeginChangeMessageFlags (50 of 84) {#beginchangemessageflags_50}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (51 of 84) {#beginchangemessageflags_51}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (52 of 84) {#beginchangemessageflags_52}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginChangeMessageFlags (53 of 84) {#beginchangemessageflags_53}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (54 of 84) {#beginchangemessageflags_54}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginChangeMessageFlags (55 of 84) {#beginchangemessageflags_55}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |

---

## BeginChangeMessageFlags (56 of 84) {#beginchangemessageflags_56}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (57 of 84) {#beginchangemessageflags_57}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (58 of 84) {#beginchangemessageflags_58}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginChangeMessageFlags (59 of 84) {#beginchangemessageflags_59}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (60 of 84) {#beginchangemessageflags_60}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginChangeMessageFlags (61 of 84) {#beginchangemessageflags_61}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |

---

## BeginChangeMessageFlags (62 of 84) {#beginchangemessageflags_62}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (63 of 84) {#beginchangemessageflags_63}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (64 of 84) {#beginchangemessageflags_64}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginChangeMessageFlags (65 of 84) {#beginchangemessageflags_65}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (66 of 84) {#beginchangemessageflags_66}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginChangeMessageFlags (67 of 84) {#beginchangemessageflags_67}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |

---

## BeginChangeMessageFlags (68 of 84) {#beginchangemessageflags_68}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (69 of 84) {#beginchangemessageflags_69}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (70 of 84) {#beginchangemessageflags_70}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginChangeMessageFlags (71 of 84) {#beginchangemessageflags_71}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (72 of 84) {#beginchangemessageflags_72}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginChangeMessageFlags (73 of 84) {#beginchangemessageflags_73}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |

---

## BeginChangeMessageFlags (74 of 84) {#beginchangemessageflags_74}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (75 of 84) {#beginchangemessageflags_75}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (76 of 84) {#beginchangemessageflags_76}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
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

## BeginChangeMessageFlags (77 of 84) {#beginchangemessageflags_77}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (78 of 84) {#beginchangemessageflags_78}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginChangeMessageFlags (79 of 84) {#beginchangemessageflags_79}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Значение флага |

---

## BeginChangeMessageFlags (80 of 84) {#beginchangemessageflags_80}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginChangeMessageFlags (81 of 84) {#beginchangemessageflags_81}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (82 of 84) {#beginchangemessageflags_82}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Значение флага |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginChangeMessageFlags (83 of 84) {#beginchangemessageflags_83}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginChangeMessageFlags (84 of 84) {#beginchangemessageflags_84}

Изменяет флаги сообщения

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginChangeMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Значение флага |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

