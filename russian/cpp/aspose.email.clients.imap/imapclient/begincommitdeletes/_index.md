---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginCommitDeletes метод"
linktitle: "BeginCommitDeletes"
articleTitle: "BeginCommitDeletes"
second_title: "Aspose.Email for C++"
description: "Начинает фиксировать удаления"
type: docs
weight: 110
url: /ru/cpp/aspose.email.clients.imap/imapclient/begincommitdeletes/
---

## BeginCommitDeletes (1 of 28) {#begincommitdeletes_1}

Начинает фиксировать удаления

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes()
```

---

## BeginCommitDeletes (2 of 28) {#begincommitdeletes_2}

Начинает фиксировать удаления

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(int32_t sleep)
```

| Параметр | Описание |
| --- | --- |
| sleep | Время ожидания завершения операции в миллисекундах |

---

## BeginCommitDeletes (3 of 28) {#begincommitdeletes_3}

Начинает фиксировать удаления

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(int32_t sleep, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sleep | Время ожидания завершения операции в миллисекундах |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginCommitDeletes (4 of 28) {#begincommitdeletes_4}

Начинает фиксировать удаления

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginCommitDeletes (5 of 28) {#begincommitdeletes_5}

Начинает фиксировать удаления

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginCommitDeletes (6 of 28) {#begincommitdeletes_6}

Начинает фиксировать удаления

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |

---

## BeginCommitDeletes (7 of 28) {#begincommitdeletes_7}

Начинает фиксировать удаления

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, int32_t sleep)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sleep | Время ожидания завершения операции в миллисекундах |

---

## BeginCommitDeletes (8 of 28) {#begincommitdeletes_8}

Начинает фиксировать удаления

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, int32_t sleep, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sleep | Время ожидания завершения операции в миллисекундах |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginCommitDeletes (9 of 28) {#begincommitdeletes_9}

Начинает фиксировать удаления

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginCommitDeletes (10 of 28) {#begincommitdeletes_10}

Начинает фиксировать удаления

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginCommitDeletes (11 of 28) {#begincommitdeletes_11}

Начинает фиксировать удаления. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор уникальных идентификаторов сообщений |

---

## BeginCommitDeletes (12 of 28) {#begincommitdeletes_12}

Начинает фиксировать удаления. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор уникальных идентификаторов сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginCommitDeletes (13 of 28) {#begincommitdeletes_13}

Начинает фиксировать удаления. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор уникальных идентификаторов сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginCommitDeletes (14 of 28) {#begincommitdeletes_14}

Начинает фиксировать удаления. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |

---

## BeginCommitDeletes (15 of 28) {#begincommitdeletes_15}

Начинает фиксировать удаления. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginCommitDeletes (16 of 28) {#begincommitdeletes_16}

Начинает фиксировать удаления. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginCommitDeletes (17 of 28) {#begincommitdeletes_17}

Начинает фиксировать удаления. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | UID сообщения |

---

## BeginCommitDeletes (18 of 28) {#begincommitdeletes_18}

Начинает фиксировать удаления. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::String uniqueId, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | UID сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginCommitDeletes (19 of 28) {#begincommitdeletes_19}

Начинает фиксировать удаления. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < IConnection > connection, System::String uniqueId, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | UID сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginCommitDeletes (20 of 28) {#begincommitdeletes_20}

Начинает фиксировать удаления. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор уникальных идентификаторов сообщений |

---

## BeginCommitDeletes (21 of 28) {#begincommitdeletes_21}

Начинает фиксировать удаления. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор уникальных идентификаторов сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginCommitDeletes (22 of 28) {#begincommitdeletes_22}

Начинает фиксировать удаления. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор уникальных идентификаторов сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginCommitDeletes (23 of 28) {#begincommitdeletes_23}

Начинает фиксировать удаления. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::String startUid, System::String endUid)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |

---

## BeginCommitDeletes (24 of 28) {#begincommitdeletes_24}

Начинает фиксировать удаления. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::String startUid, System::String endUid, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginCommitDeletes (25 of 28) {#begincommitdeletes_25}

Начинает фиксировать удаления. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::String startUid, System::String endUid, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginCommitDeletes (26 of 28) {#begincommitdeletes_26}

Начинает фиксировать удаления. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | UID сообщения |

---

## BeginCommitDeletes (27 of 28) {#begincommitdeletes_27}

Начинает фиксировать удаления. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::String uniqueId, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | UID сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginCommitDeletes (28 of 28) {#begincommitdeletes_28}

Начинает фиксировать удаления. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCommitDeletes(System::String uniqueId, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | UID сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

