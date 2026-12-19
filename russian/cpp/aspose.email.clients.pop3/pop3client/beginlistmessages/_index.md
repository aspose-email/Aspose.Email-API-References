---
title: "Aspose::Email::Clients::Pop3::Pop3Client::BeginListMessages метод"
linktitle: "BeginListMessages"
articleTitle: "BeginListMessages"
second_title: "Aspose.Email for C++"
description: "Начинает асинхронно выполнять операцию ListMessages"
type: docs
weight: 130
url: /ru/cpp/aspose.email.clients.pop3/pop3client/beginlistmessages/
---

## BeginListMessages (1 of 25) {#beginlistmessages_1}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages()
```

---

## BeginListMessages (2 of 25) {#beginlistmessages_2}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (3 of 25) {#beginlistmessages_3}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (4 of 25) {#beginlistmessages_4}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |

---

## BeginListMessages (5 of 25) {#beginlistmessages_5}

Запускает операцию ListMessage асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, Pop3ListFields fields, bool closeTransaction, System::SharedPtr < Tools::Search::MailQuery > query, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| поля | Поля, которые мы хотим получить |
| closeTransaction | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| запрос | Объект MailQuery. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (6 of 25) {#beginlistmessages_6}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (7 of 25) {#beginlistmessages_7}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (8 of 25) {#beginlistmessages_8}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumberLst | список sequenceNumber для Pop3MessageInfo, получаемый с сервера. |

---

## BeginListMessages (9 of 25) {#beginlistmessages_9}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumberLst | список sequenceNumber для Pop3MessageInfo, получаемый с сервера. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (10 of 25) {#beginlistmessages_10}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumberLst | список sequenceNumber для Pop3MessageInfo, получаемый с сервера. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (11 of 25) {#beginlistmessages_11}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueIdLst | список UniqueId для Pop3MessageInfo, получаемый с сервера. |

---

## BeginListMessages (12 of 25) {#beginlistmessages_12}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueIdLst | список UniqueId для Pop3MessageInfo, получаемый с сервера. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (13 of 25) {#beginlistmessages_13}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueIdLst | список UniqueId для Pop3MessageInfo, получаемый с сервера. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (14 of 25) {#beginlistmessages_14}

Запускает операцию ListMessage асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| запрос | MailQuery, представляющий запрос поиска. |

---

## BeginListMessages (15 of 25) {#beginlistmessages_15}

Запускает операцию ListMessage асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < Tools::Search::MailQuery > query, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| запрос | Объект MailQuery. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (16 of 25) {#beginlistmessages_16}

Запускает операцию ListMessage асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < Tools::Search::MailQuery > query, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| запрос | Объект MailQuery. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (17 of 25) {#beginlistmessages_17}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumberLst | список sequenceNumber для Pop3MessageInfo, получаемый с сервера. |

---

## BeginListMessages (18 of 25) {#beginlistmessages_18}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumberLst | список sequenceNumber для Pop3MessageInfo, получаемый с сервера. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (19 of 25) {#beginlistmessages_19}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumberLst | список sequenceNumber для Pop3MessageInfo, получаемый с сервера. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (20 of 25) {#beginlistmessages_20}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst)
```

| Параметр | Описание |
| --- | --- |
| uniqueIdLst | список UniqueId для Pop3MessageInfo, получаемый с сервера. |

---

## BeginListMessages (21 of 25) {#beginlistmessages_21}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| uniqueIdLst | список UniqueId для Pop3MessageInfo, получаемый с сервера. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (22 of 25) {#beginlistmessages_22}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| uniqueIdLst | список UniqueId для Pop3MessageInfo, получаемый с сервера. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (23 of 25) {#beginlistmessages_23}

Запускает операцию ListMessage асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| запрос | MailQuery, представляющий запрос поиска. |

---

## BeginListMessages (24 of 25) {#beginlistmessages_24}

Запускает операцию ListMessage асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < Tools::Search::MailQuery > query, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| запрос | Объект MailQuery. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (25 of 25) {#beginlistmessages_25}

Запускает операцию ListMessage асинхронно

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < Tools::Search::MailQuery > query, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| запрос | Объект MailQuery. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

