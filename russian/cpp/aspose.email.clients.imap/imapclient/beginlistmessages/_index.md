---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginListMessages метод"
linktitle: "BeginListMessages"
articleTitle: "BeginListMessages"
second_title: "Aspose.Email for C++"
description: "Начинает асинхронное получение списка сообщений в текущей папке"
type: docs
weight: 310
url: /ru/cpp/aspose.email.clients.imap/imapclient/beginlistmessages/
---

## BeginListMessages (1 of 44) {#beginlistmessages_1}

Начинает асинхронное получение списка сообщений в текущей папке

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages()
```

---

## BeginListMessages (2 of 44) {#beginlistmessages_2}

Начинает получение списка сообщений в текущей папке, у которых последовательность модификаций больше указанного значения. Пожалуйста, смотрите подробнее https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| modificationSequence | Последовательность модификаций |

---

## BeginListMessages (3 of 44) {#beginlistmessages_3}

Начинает получение списка сообщений в текущей папке, у которых последовательность модификаций больше указанного значения. Пожалуйста, смотрите подробнее https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| modificationSequence | Последовательность модификаций |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (4 of 44) {#beginlistmessages_4}

Начинает получение списка сообщений в текущей папке, у которых последовательность модификаций больше указанного значения. Пожалуйста, смотрите подробнее https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| modificationSequence | Последовательность модификаций |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (5 of 44) {#beginlistmessages_5}

Начинает асинхронное получение списка сообщений в текущей папке

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (6 of 44) {#beginlistmessages_6}

Начинает асинхронное получение списка сообщений в текущей папке

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (7 of 44) {#beginlistmessages_7}

Начинает получение списка сообщений в текущей папке. Пожалуйста, смотрите подробнее https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, int32_t maxNumberOfMessages)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| maxNumberOfMessages | Максимальное количество сообщений. |

---

## BeginListMessages (8 of 44) {#beginlistmessages_8}

Начинает получение списка сообщений в текущей папке. Пожалуйста, смотрите подробнее https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, int32_t maxNumberOfMessages, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| maxNumberOfMessages | Максимальное количество сообщений. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (9 of 44) {#beginlistmessages_9}

Начинает получение списка сообщений в текущей папке. Пожалуйста, смотрите подробнее https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, int32_t maxNumberOfMessages, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| maxNumberOfMessages | Максимальное количество сообщений. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (10 of 44) {#beginlistmessages_10}

Начинает получение списка сообщений в текущей папке, у которых последовательность модификаций больше указанного значения. Пожалуйста, смотрите подробнее https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| modificationSequence | Последовательность модификаций |

---

## BeginListMessages (11 of 44) {#beginlistmessages_11}

Начинает получение списка сообщений в текущей папке, у которых последовательность модификаций больше указанного значения. Пожалуйста, смотрите подробнее https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, int64_t modificationSequence, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| modificationSequence | Последовательность модификаций |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (12 of 44) {#beginlistmessages_12}

Начинает получение списка сообщений в текущей папке, у которых последовательность модификаций больше указанного значения. Пожалуйста, смотрите подробнее https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, int64_t modificationSequence, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| modificationSequence | Последовательность модификаций |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (13 of 44) {#beginlistmessages_13}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, ImapListFields fieldsList, int32_t maxNumberOfMessages)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка для получения сообщений. |
| fieldsList | Поля, которые могут быть получены с сервера. |
| maxNumberOfMessages | Максимальное количество сообщений. |

---

## BeginListMessages (14 of 44) {#beginlistmessages_14}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, ImapListFields fieldsList, int32_t maxNumberOfMessages, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка для получения сообщений. |
| fieldsList | Поля, которые могут быть получены с сервера. |
| maxNumberOfMessages | Максимальное количество сообщений. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (15 of 44) {#beginlistmessages_15}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, ImapListFields fieldsList, int32_t maxNumberOfMessages, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка для получения сообщений. |
| fieldsList | Поля, которые могут быть получены с сервера. |
| maxNumberOfMessages | Максимальное количество сообщений. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (16 of 44) {#beginlistmessages_16}

Начинает получение списка сообщений в текущей папке, у которых последовательность модификаций больше указанного значения. Пожалуйста, смотрите подробнее https://tools.ietf.org/html/rfc7162

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, int64_t modificationSequence, bool retrieveRecursively, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка для получения сообщений. |
| modificationSequence | Последовательность модификаций |
| retrieveRecursively | Указывает, нужно ли получать сообщения рекурсивно. |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (17 of 44) {#beginlistmessages_17}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка для получения сообщений. |
| sequenceNumberLst | Список номеров последовательностей для ImapMessageInfo, которые нужно получить с сервера. |

---

## BeginListMessages (18 of 44) {#beginlistmessages_18}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка для получения сообщений. |
| sequenceNumberLst | Список номеров последовательностей для ImapMessageInfo, которые нужно получить с сервера. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (19 of 44) {#beginlistmessages_19}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка для получения сообщений. |
| sequenceNumberLst | Список номеров последовательностей для ImapMessageInfo, которые нужно получить с сервера. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (20 of 44) {#beginlistmessages_20}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка для получения сообщений. |
| uniqueIdLst | Список уникальных идентификаторов для ImapMessageInfo, которые нужно получить с сервера. |

---

## BeginListMessages (21 of 44) {#beginlistmessages_21}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка для получения сообщений. |
| uniqueIdLst | Список уникальных идентификаторов для ImapMessageInfo, которые нужно получить с сервера. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (22 of 44) {#beginlistmessages_22}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка для получения сообщений. |
| uniqueIdLst | Список уникальных идентификаторов для ImapMessageInfo, которые нужно получить с сервера. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (23 of 44) {#beginlistmessages_23}

Начинает асинхронное получение списка сообщений в текущей папке

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Расположение сообщений |
| запрос | MailQuery, представляющий запрос поиска. |
| maxNumberOfMessages | Максимальное количество сообщений. |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (24 of 44) {#beginlistmessages_24}

Начинает асинхронное получение списка сообщений в текущей папке

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| запрос | MailQuery, представляющий запрос поиска. |

---

## BeginListMessages (25 of 44) {#beginlistmessages_25}

Начинает асинхронное получение списка сообщений в текущей папке

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages)
```

| Параметр | Описание |
| --- | --- |
| запрос | MailQuery, представляющий запрос поиска. |
| maxNumberOfMessages | Максимальное количество сообщений. |

---

## BeginListMessages (26 of 44) {#beginlistmessages_26}

Начинает асинхронное получение списка сообщений в текущей папке

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| запрос | MailQuery, представляющий запрос поиска. |
| maxNumberOfMessages | Максимальное количество сообщений. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (27 of 44) {#beginlistmessages_27}

Начинает асинхронное получение списка сообщений в текущей папке

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::SharedPtr < Tools::Search::MailQuery > query, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| запрос | MailQuery, представляющий запрос поиска. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (28 of 44) {#beginlistmessages_28}

Начинает асинхронное получение списка сообщений в текущей папке

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| folderName | Расположение сообщений |

---

## BeginListMessages (29 of 44) {#beginlistmessages_29}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, ImapListFields fieldsList, int32_t maxNumberOfMessages)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка для получения сообщений. |
| fieldsList | Поля, которые могут быть получены с сервера. |
| maxNumberOfMessages | Максимальное количество сообщений. |

---

## BeginListMessages (30 of 44) {#beginlistmessages_30}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, ImapListFields fieldsList, int32_t maxNumberOfMessages, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка для получения сообщений. |
| fieldsList | Поля, которые могут быть получены с сервера. |
| maxNumberOfMessages | Максимальное количество сообщений. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (31 of 44) {#beginlistmessages_31}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, ImapListFields fieldsList, int32_t maxNumberOfMessages, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка для получения сообщений. |
| fieldsList | Поля, которые могут быть получены с сервера. |
| maxNumberOfMessages | Максимальное количество сообщений. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (32 of 44) {#beginlistmessages_32}

Начинает асинхронное получение списка сообщений в текущей папке

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка для получения сообщений. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (33 of 44) {#beginlistmessages_33}

Начинает асинхронное получение списка сообщений в текущей папке

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка для получения сообщений. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (34 of 44) {#beginlistmessages_34}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка для получения сообщений. |
| sequenceNumberLst | Список номеров последовательностей для ImapMessageInfo, которые нужно получить с сервера. |

---

## BeginListMessages (35 of 44) {#beginlistmessages_35}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка для получения сообщений. |
| sequenceNumberLst | Список номеров последовательностей для ImapMessageInfo, которые нужно получить с сервера. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (36 of 44) {#beginlistmessages_36}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка для получения сообщений. |
| sequenceNumberLst | Список номеров последовательностей для ImapMessageInfo, которые нужно получить с сервера. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (37 of 44) {#beginlistmessages_37}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка для получения сообщений. |
| uniqueIdLst | Список уникальных идентификаторов для ImapMessageInfo, которые нужно получить с сервера. |

---

## BeginListMessages (38 of 44) {#beginlistmessages_38}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка для получения сообщений. |
| uniqueIdLst | Список уникальных идентификаторов для ImapMessageInfo, которые нужно получить с сервера. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (39 of 44) {#beginlistmessages_39}

Начинает асинхронно выполнять операцию ListMessages

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка для получения сообщений. |
| uniqueIdLst | Список уникальных идентификаторов для ImapMessageInfo, которые нужно получить с сервера. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (40 of 44) {#beginlistmessages_40}

Начинает асинхронное получение списка сообщений в текущей папке

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| folderName | Расположение сообщений |
| запрос | MailQuery, представляющий запрос поиска. |

---

## BeginListMessages (41 of 44) {#beginlistmessages_41}

Начинает асинхронное получение списка сообщений в текущей папке

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages)
```

| Параметр | Описание |
| --- | --- |
| folderName | Расположение сообщений |
| запрос | MailQuery, представляющий запрос поиска. |
| maxNumberOfMessages | Максимальное количество сообщений. |

---

## BeginListMessages (42 of 44) {#beginlistmessages_42}

Начинает асинхронное получение списка сообщений в текущей папке

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| folderName | Расположение сообщений |
| запрос | MailQuery, представляющий запрос поиска. |
| maxNumberOfMessages | Максимальное количество сообщений. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginListMessages (43 of 44) {#beginlistmessages_43}

Начинает асинхронное получение списка сообщений в текущей папке

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| folderName | Расположение сообщений |
| запрос | MailQuery, представляющий запрос поиска. |
| maxNumberOfMessages | Максимальное количество сообщений. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginListMessages (44 of 44) {#beginlistmessages_44}

Начинает асинхронное получение списка сообщений

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginListMessages(System::String folderName, System::SharedPtr < Tools::Search::MailQuery > query, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| folderName | Расположение сообщений |
| запрос | MailQuery, представляющий запрос поиска. |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

