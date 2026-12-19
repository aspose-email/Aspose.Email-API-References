---
title: "Aspose::Email::Clients::Imap::ImapClient::ListMessages метод"
linktitle: "ListMessages"
articleTitle: "ListMessages"
second_title: "Aspose.Email for C++"
description: "Получает список сообщений в текущей папке"
type: docs
weight: 1590
url: /ru/cpp/aspose.email.clients.imap/imapclient/listmessages/
---

## ListMessages (1 of 27) {#listmessages_1}

Получает список сообщений в текущей папке

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages()
```

---

## ListMessages (2 of 27) {#listmessages_2}

Получает список сообщений в текущей папке

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(bool retrieveRecursively)
```

| Параметр | Описание |
| --- | --- |
| retrieveRecursively | Указывает, нужно ли получать сообщения рекурсивно. |

---

## ListMessages (3 of 27) {#listmessages_3}

Получает список сообщений в текущей папке.

**Returns:** Collection of ImapMessageInfo representing the messages information.

```cpp
ListMessages(int32_t maxNumberOfMessages)
```

| Параметр | Описание |
| --- | --- |
| maxNumberOfMessages | Максимальное количество сообщений. |

---

## ListMessages (4 of 27) {#listmessages_4}

Получает список сообщений в текущей папке, у которых последовательность модификации больше указанного значения. Пожалуйста, см. подробнее https://tools.ietf.org/html/rfc7162

**Returns:** Collection of ImapMessageInfo representing the messages information.

```cpp
ListMessages(int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| modificationSequence | Последовательность модификаций |

---

## ListMessages (5 of 27) {#listmessages_5}

Получает список сообщений в текущей папке

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(System::SharedPtr < IConnection > connection)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |

---

## ListMessages (6 of 27) {#listmessages_6}

Получает список сообщений в текущей папке

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(System::SharedPtr < IConnection > connection, bool retrieveRecursively)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| retrieveRecursively | Указывает, нужно ли получать сообщения рекурсивно. |

---

## ListMessages (7 of 27) {#listmessages_7}

Получает список сообщений в текущей папке.

**Returns:** Collection of ImapMessageInfo representing the messages information.

```cpp
ListMessages(System::SharedPtr < IConnection > connection, int32_t maxNumberOfMessages)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| maxNumberOfMessages | Максимальное количество сообщений. |

---

## ListMessages (8 of 27) {#listmessages_8}

Получает список сообщений в текущей папке, у которых последовательность модификации больше указанного значения. Пожалуйста, см. подробнее https://tools.ietf.org/html/rfc7162

**Returns:** Collection of ImapMessageInfo representing the messages information.

```cpp
ListMessages(System::SharedPtr < IConnection > connection, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| modificationSequence | Последовательность модификаций |

---

## ListMessages (9 of 27) {#listmessages_9}

Получает список сообщений в текущей папке.

**Returns:** Collection of ImapMessageInfo objects.

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| запрос | MailQuery, представляющий запрос поиска. |

---

## ListMessages (10 of 27) {#listmessages_10}

Получает список сообщений в текущей папке.

**Returns:** Collection of ImapMessageInfo objects.

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| запрос | MailQuery, представляющий запрос поиска. |
| maxNumberOfMessages | Максимальное количество сообщений. |

---

## ListMessages (11 of 27) {#listmessages_11}

Получает список сообщений в указанной папке

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка для получения сообщений. |

---

## ListMessages (12 of 27) {#listmessages_12}

Получает список сообщений в указанной папке

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::String folderName, bool retrieveRecursively)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка для получения сообщений. |
| retrieveRecursively | Указывает, нужно ли получать сообщения рекурсивно. |

---

## ListMessages (13 of 27) {#listmessages_13}

Перечисляет сообщения. Получает информацию о каждом сообщении

**Returns:** ImapMessageInfoCollection

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::String folderName, ImapListFields fieldsList, int32_t maxNumberOfMessages)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка для получения сообщений. |
| fieldsList | Поля, которые могут быть получены с сервера. |
| maxNumberOfMessages | Максимальное количество сообщений. |

---

## ListMessages (14 of 27) {#listmessages_14}

Получает список сообщений в указанной папке

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::String folderName, int64_t modificationSequence, bool retrieveRecursively, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка для получения сообщений. |
| modificationSequence | Последовательность модификаций |
| retrieveRecursively | Указывает, нужно ли получать сообщения рекурсивно. |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |

---

## ListMessages (15 of 27) {#listmessages_15}

Перечисляет сообщения. Получает информацию о каждом сообщении

**Returns:** ImapMessageInfoCollection

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка для получения сообщений. |
| sequenceNumberLst | Список номеров последовательностей для ImapMessageInfo, которые нужно получить с сервера. |

---

## ListMessages (16 of 27) {#listmessages_16}

Перечисляет сообщения. Получает информацию о каждом сообщении

**Returns:** ImapMessageInfoCollection

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка для получения сообщений. |
| uniqueIdLst | Список уникальных идентификаторов для ImapMessageInfo, которые нужно получить с сервера. |

---

## ListMessages (17 of 27) {#listmessages_17}

Получает список сообщений в текущей папке.

**Returns:** Collection of ImapMessageInfo objects.

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Расположение сообщений |
| запрос | MailQuery, представляющий запрос поиска. |
| maxNumberOfMessages | Максимальное количество сообщений. |

---

## ListMessages (18 of 27) {#listmessages_18}

Получает список сообщений в текущей папке

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| Параметр | Описание |
| --- | --- |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |

---

## ListMessages (19 of 27) {#listmessages_19}

Получает список сообщений в текущей папке.

**Returns:** Collection of ImapMessageInfo objects.

```cpp
ListMessages(System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| запрос | MailQuery, представляющий запрос поиска. |

---

## ListMessages (20 of 27) {#listmessages_20}

Получает список сообщений в текущей папке.

**Returns:** Collection of ImapMessageInfo objects.

```cpp
ListMessages(System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages)
```

| Параметр | Описание |
| --- | --- |
| запрос | MailQuery, представляющий запрос поиска. |
| maxNumberOfMessages | Максимальное количество сообщений. |

---

## ListMessages (21 of 27) {#listmessages_21}

Получает список сообщений в указанной папке

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка для получения сообщений. |

---

## ListMessages (22 of 27) {#listmessages_22}

Получает список сообщений в указанной папке

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(System::String folderName, bool retrieveRecursively)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка для получения сообщений. |
| retrieveRecursively | Указывает, нужно ли получать сообщения рекурсивно. |

---

## ListMessages (23 of 27) {#listmessages_23}

Получает список сообщений в указанной папке

**Returns:** Collection of ImapMessageInfo objects

```cpp
ListMessages(System::String folderName, bool retrieveRecursively, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка для получения сообщений. |
| retrieveRecursively | Указывает, нужно ли получать сообщения рекурсивно. |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |

---

## ListMessages (24 of 27) {#listmessages_24}

Перечисляет сообщения. Получает информацию о каждом сообщении

**Returns:** ImapMessageInfoCollection

```cpp
ListMessages(System::String folderName, ImapListFields fieldsList, int32_t maxNumberOfMessages)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка для получения сообщений. |
| fieldsList | Поля, которые могут быть получены с сервера. |
| maxNumberOfMessages | Максимальное количество сообщений. |

---

## ListMessages (25 of 27) {#listmessages_25}

Перечисляет сообщения. Получает информацию о каждом сообщении

**Returns:** ImapMessageInfoCollection

```cpp
ListMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка для получения сообщений. |
| sequenceNumberLst | Список номеров последовательностей для ImapMessageInfo, которые нужно получить с сервера. |

---

## ListMessages (26 of 27) {#listmessages_26}

Перечисляет сообщения. Получает информацию о каждом сообщении

**Returns:** ImapMessageInfoCollection

```cpp
ListMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка для получения сообщений. |
| uniqueIdLst | Список уникальных идентификаторов для ImapMessageInfo, которые нужно получить с сервера. |

---

## ListMessages (27 of 27) {#listmessages_27}

Получает список сообщений в текущей папке.

**Returns:** Collection of ImapMessageInfo objects.

```cpp
ListMessages(System::String folderName, System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfMessages)
```

| Параметр | Описание |
| --- | --- |
| folderName | Расположение сообщений |
| запрос | MailQuery, представляющий запрос поиска. |
| maxNumberOfMessages | Максимальное количество сообщений. |

