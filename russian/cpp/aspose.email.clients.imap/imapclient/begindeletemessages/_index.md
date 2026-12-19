---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginDeleteMessages метод"
linktitle: "BeginDeleteMessages"
articleTitle: "BeginDeleteMessages"
second_title: "Aspose.Email for C++"
description: "Помечает сообщение с указанным номером последовательности как удалённое асинхронно"
type: docs
weight: 170
url: /ru/cpp/aspose.email.clients.imap/imapclient/begindeletemessages/
---

## BeginDeleteMessages (1 of 96) {#begindeletemessages_1}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(int32_t startSequence, int32_t endSequence)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |

---

## BeginDeleteMessages (2 of 96) {#begindeletemessages_2}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(int32_t startSequence, int32_t endSequence, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (3 of 96) {#begindeletemessages_3}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(int32_t startSequence, int32_t endSequence, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (4 of 96) {#begindeletemessages_4}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(int32_t startSequence, int32_t endSequence, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (5 of 96) {#begindeletemessages_5}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(int32_t startSequence, int32_t endSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (6 of 96) {#begindeletemessages_6}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(int32_t startSequence, int32_t endSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (7 of 96) {#begindeletemessages_7}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |

---

## BeginDeleteMessages (8 of 96) {#begindeletemessages_8}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (9 of 96) {#begindeletemessages_9}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (10 of 96) {#begindeletemessages_10}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (11 of 96) {#begindeletemessages_11}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (12 of 96) {#begindeletemessages_12}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (13 of 96) {#begindeletemessages_13}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |

---

## BeginDeleteMessages (14 of 96) {#begindeletemessages_14}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (15 of 96) {#begindeletemessages_15}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (16 of 96) {#begindeletemessages_16}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (17 of 96) {#begindeletemessages_17}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (18 of 96) {#begindeletemessages_18}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (19 of 96) {#begindeletemessages_19}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo для удаления |

---

## BeginDeleteMessages (20 of 96) {#begindeletemessages_20}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (21 of 96) {#begindeletemessages_21}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, bool commitNow, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (22 of 96) {#begindeletemessages_22}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (23 of 96) {#begindeletemessages_23}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (24 of 96) {#begindeletemessages_24}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (25 of 96) {#begindeletemessages_25}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (26 of 96) {#begindeletemessages_26}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (27 of 96) {#begindeletemessages_27}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (28 of 96) {#begindeletemessages_28}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (29 of 96) {#begindeletemessages_29}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (30 of 96) {#begindeletemessages_30}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (31 of 96) {#begindeletemessages_31}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |

---

## BeginDeleteMessages (32 of 96) {#begindeletemessages_32}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (33 of 96) {#begindeletemessages_33}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, bool commitNow, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (34 of 96) {#begindeletemessages_34}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (35 of 96) {#begindeletemessages_35}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (36 of 96) {#begindeletemessages_36}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (37 of 96) {#begindeletemessages_37}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (38 of 96) {#begindeletemessages_38}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (39 of 96) {#begindeletemessages_39}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (40 of 96) {#begindeletemessages_40}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (41 of 96) {#begindeletemessages_41}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (42 of 96) {#begindeletemessages_42}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (43 of 96) {#begindeletemessages_43}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |

---

## BeginDeleteMessages (44 of 96) {#begindeletemessages_44}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (45 of 96) {#begindeletemessages_45}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, bool commitNow, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (46 of 96) {#begindeletemessages_46}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (47 of 96) {#begindeletemessages_47}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (48 of 96) {#begindeletemessages_48}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, int64_t modificationSequence, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (49 of 96) {#begindeletemessages_49}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (50 of 96) {#begindeletemessages_50}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (51 of 96) {#begindeletemessages_51}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (52 of 96) {#begindeletemessages_52}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (53 of 96) {#begindeletemessages_53}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (54 of 96) {#begindeletemessages_54}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (55 of 96) {#begindeletemessages_55}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |

---

## BeginDeleteMessages (56 of 96) {#begindeletemessages_56}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (57 of 96) {#begindeletemessages_57}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (58 of 96) {#begindeletemessages_58}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (59 of 96) {#begindeletemessages_59}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (60 of 96) {#begindeletemessages_60}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (61 of 96) {#begindeletemessages_61}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo для удаления |

---

## BeginDeleteMessages (62 of 96) {#begindeletemessages_62}

Запускает асинхронное удаление сообщений. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (63 of 96) {#begindeletemessages_63}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, bool commitNow, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (64 of 96) {#begindeletemessages_64}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (65 of 96) {#begindeletemessages_65}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (66 of 96) {#begindeletemessages_66}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (67 of 96) {#begindeletemessages_67}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (68 of 96) {#begindeletemessages_68}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (69 of 96) {#begindeletemessages_69}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (70 of 96) {#begindeletemessages_70}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (71 of 96) {#begindeletemessages_71}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (72 of 96) {#begindeletemessages_72}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (73 of 96) {#begindeletemessages_73}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |

---

## BeginDeleteMessages (74 of 96) {#begindeletemessages_74}

Запускает асинхронное удаление сообщений. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (75 of 96) {#begindeletemessages_75}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, bool commitNow, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (76 of 96) {#begindeletemessages_76}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (77 of 96) {#begindeletemessages_77}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (78 of 96) {#begindeletemessages_78}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (79 of 96) {#begindeletemessages_79}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (80 of 96) {#begindeletemessages_80}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (81 of 96) {#begindeletemessages_81}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (82 of 96) {#begindeletemessages_82}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (83 of 96) {#begindeletemessages_83}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (84 of 96) {#begindeletemessages_84}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (85 of 96) {#begindeletemessages_85}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |

---

## BeginDeleteMessages (86 of 96) {#begindeletemessages_86}

Запускает асинхронное удаление сообщений. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (87 of 96) {#begindeletemessages_87}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, bool commitNow, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (88 of 96) {#begindeletemessages_88}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (89 of 96) {#begindeletemessages_89}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessages (90 of 96) {#begindeletemessages_90}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, int64_t modificationSequence, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessages (91 of 96) {#begindeletemessages_91}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (92 of 96) {#begindeletemessages_92}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (93 of 96) {#begindeletemessages_93}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (94 of 96) {#begindeletemessages_94}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessages (95 of 96) {#begindeletemessages_95}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessages (96 of 96) {#begindeletemessages_96}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessages(System::String startUid, System::String endUid, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

