---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginDeleteMessage метод"
linktitle: "BeginDeleteMessage"
articleTitle: "BeginDeleteMessage"
second_title: "Aspose.Email for C++"
description: "Помечает сообщение с указанным номером последовательности как удалённое асинхронно"
type: docs
weight: 160
url: /ru/cpp/aspose.email.clients.imap/imapclient/begindeletemessage/
---

## BeginDeleteMessage (1 of 36) {#begindeletemessage_1}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |

---

## BeginDeleteMessage (2 of 36) {#begindeletemessage_2}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(int32_t sequenceNumber, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessage (3 of 36) {#begindeletemessage_3}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(int32_t sequenceNumber, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessage (4 of 36) {#begindeletemessage_4}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(int32_t sequenceNumber, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessage (5 of 36) {#begindeletemessage_5}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(int32_t sequenceNumber, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessage (6 of 36) {#begindeletemessage_6}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(int32_t sequenceNumber, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessage (7 of 36) {#begindeletemessage_7}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |

---

## BeginDeleteMessage (8 of 36) {#begindeletemessage_8}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessage (9 of 36) {#begindeletemessage_9}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessage (10 of 36) {#begindeletemessage_10}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessage (11 of 36) {#begindeletemessage_11}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessage (12 of 36) {#begindeletemessage_12}

Помечает сообщение с указанным номером последовательности как удалённое асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessage (13 of 36) {#begindeletemessage_13}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |

---

## BeginDeleteMessage (14 of 36) {#begindeletemessage_14}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessage (15 of 36) {#begindeletemessage_15}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, bool commitNow, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessage (16 of 36) {#begindeletemessage_16}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessage (17 of 36) {#begindeletemessage_17}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessage (18 of 36) {#begindeletemessage_18}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessage (19 of 36) {#begindeletemessage_19}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessage (20 of 36) {#begindeletemessage_20}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessage (21 of 36) {#begindeletemessage_21}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessage (22 of 36) {#begindeletemessage_22}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessage (23 of 36) {#begindeletemessage_23}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessage (24 of 36) {#begindeletemessage_24}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessage (25 of 36) {#begindeletemessage_25}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |

---

## BeginDeleteMessage (26 of 36) {#begindeletemessage_26}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessage (27 of 36) {#begindeletemessage_27}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, bool commitNow, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessage (28 of 36) {#begindeletemessage_28}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessage (29 of 36) {#begindeletemessage_29}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## BeginDeleteMessage (30 of 36) {#begindeletemessage_30}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, int64_t modificationSequence, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## BeginDeleteMessage (31 of 36) {#begindeletemessage_31}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessage (32 of 36) {#begindeletemessage_32}

Запускает асинхронное удаление сообщения. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, int64_t modificationSequence, bool commitNow, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessage (33 of 36) {#begindeletemessage_33}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessage (34 of 36) {#begindeletemessage_34}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginDeleteMessage (35 of 36) {#begindeletemessage_35}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginDeleteMessage (36 of 36) {#begindeletemessage_36}

Запускает асинхронное удаление сообщения.

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginDeleteMessage(System::String uniqueId, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

