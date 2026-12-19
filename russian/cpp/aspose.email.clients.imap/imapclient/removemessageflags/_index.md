---
title: "Aspose::Email::Clients::Imap::ImapClient::RemoveMessageFlags метод"
linktitle: "RemoveMessageFlags"
articleTitle: "RemoveMessageFlags"
second_title: "Aspose.Email for C++"
description: "Удаляет флаги сообщения"
type: docs
weight: 1680
url: /ru/cpp/aspose.email.clients.imap/imapclient/removemessageflags/
---

## RemoveMessageFlags (1 of 28) {#removemessageflags_1}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |

---

## RemoveMessageFlags (2 of 28) {#removemessageflags_2}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (3 of 28) {#removemessageflags_3}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Флаги, которые нужно удалить |

---

## RemoveMessageFlags (4 of 28) {#removemessageflags_4}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Флаги, которые нужно удалить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (5 of 28) {#removemessageflags_5}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |

---

## RemoveMessageFlags (6 of 28) {#removemessageflags_6}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (7 of 28) {#removemessageflags_7}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Флаги, которые нужно удалить |

---

## RemoveMessageFlags (8 of 28) {#removemessageflags_8}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Флаги, которые нужно удалить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (9 of 28) {#removemessageflags_9}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Флаги, которые нужно удалить |

---

## RemoveMessageFlags (10 of 28) {#removemessageflags_10}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Флаги, которые нужно удалить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (11 of 28) {#removemessageflags_11}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Флаги, которые нужно изменить |

---

## RemoveMessageFlags (12 of 28) {#removemessageflags_12}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (13 of 28) {#removemessageflags_13}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Флаги, которые нужно изменить |

---

## RemoveMessageFlags (14 of 28) {#removemessageflags_14}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID сообщений |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (15 of 28) {#removemessageflags_15}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Флаги, которые нужно изменить |

---

## RemoveMessageFlags (16 of 28) {#removemessageflags_16}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (17 of 28) {#removemessageflags_17}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |

---

## RemoveMessageFlags (18 of 28) {#removemessageflags_18}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (19 of 28) {#removemessageflags_19}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Флаги, которые нужно удалить |

---

## RemoveMessageFlags (20 of 28) {#removemessageflags_20}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Флаги, которые нужно удалить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (21 of 28) {#removemessageflags_21}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Флаги, которые нужно изменить |

---

## RemoveMessageFlags (22 of 28) {#removemessageflags_22}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (23 of 28) {#removemessageflags_23}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Флаги, которые нужно изменить |

---

## RemoveMessageFlags (24 of 28) {#removemessageflags_24}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (25 of 28) {#removemessageflags_25}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Флаги, которые нужно изменить |

---

## RemoveMessageFlags (26 of 28) {#removemessageflags_26}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## RemoveMessageFlags (27 of 28) {#removemessageflags_27}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |

---

## RemoveMessageFlags (28 of 28) {#removemessageflags_28}

Удаляет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
RemoveMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| флаги | Флаги, которые нужно добавить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

