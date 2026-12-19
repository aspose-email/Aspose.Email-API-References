---
title: "Aspose::Email::Clients::Imap::ImapClient::AddMessageFlags метод"
linktitle: "AddMessageFlags"
articleTitle: "AddMessageFlags"
second_title: "Aspose.Email for C++"
description: "Добавляет флаги к сообщению"
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.imap/imapclient/addmessageflags/
---

## AddMessageFlags (1 of 28) {#addmessageflags_1}

Добавляет флаги к сообщению

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |

---

## AddMessageFlags (2 of 28) {#addmessageflags_2}

Добавляет флаги к сообщению

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (3 of 28) {#addmessageflags_3}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Флаги, которые нужно удалить |

---

## AddMessageFlags (4 of 28) {#addmessageflags_4}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Флаги, которые нужно удалить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (5 of 28) {#addmessageflags_5}

Добавляет флаги к сообщению

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |

---

## AddMessageFlags (6 of 28) {#addmessageflags_6}

Добавляет флаги к сообщению

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (7 of 28) {#addmessageflags_7}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Флаги, которые нужно удалить |

---

## AddMessageFlags (8 of 28) {#addmessageflags_8}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Флаги, которые нужно удалить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (9 of 28) {#addmessageflags_9}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Флаги, которые нужно удалить |

---

## AddMessageFlags (10 of 28) {#addmessageflags_10}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Флаги, которые нужно удалить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (11 of 28) {#addmessageflags_11}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Флаги, которые нужно изменить |

---

## AddMessageFlags (12 of 28) {#addmessageflags_12}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (13 of 28) {#addmessageflags_13}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Флаги, которые нужно изменить |

---

## AddMessageFlags (14 of 28) {#addmessageflags_14}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (15 of 28) {#addmessageflags_15}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Флаги, которые нужно изменить |

---

## AddMessageFlags (16 of 28) {#addmessageflags_16}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (17 of 28) {#addmessageflags_17}

Добавляет флаги к сообщению

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |

---

## AddMessageFlags (18 of 28) {#addmessageflags_18}

Добавляет флаги к сообщению

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (19 of 28) {#addmessageflags_19}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Флаги, которые нужно удалить |

---

## AddMessageFlags (20 of 28) {#addmessageflags_20}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Флаги, которые нужно удалить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (21 of 28) {#addmessageflags_21}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Флаги, которые нужно изменить |

---

## AddMessageFlags (22 of 28) {#addmessageflags_22}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (23 of 28) {#addmessageflags_23}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Флаги, которые нужно изменить |

---

## AddMessageFlags (24 of 28) {#addmessageflags_24}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (25 of 28) {#addmessageflags_25}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Флаги, которые нужно изменить |

---

## AddMessageFlags (26 of 28) {#addmessageflags_26}

Добавляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## AddMessageFlags (27 of 28) {#addmessageflags_27}

Добавляет флаги к сообщению

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |

---

## AddMessageFlags (28 of 28) {#addmessageflags_28}

Добавляет флаги к сообщению

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
AddMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

