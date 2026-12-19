---
title: "Aspose::Email::Clients::Imap::ImapClient::ChangeMessageFlags метод"
linktitle: "ChangeMessageFlags"
articleTitle: "ChangeMessageFlags"
second_title: "Aspose.Email for C++"
description: "Изменяет флаги сообщения"
type: docs
weight: 520
url: /ru/cpp/aspose.email.clients.imap/imapclient/changemessageflags/
---

## ChangeMessageFlags (1 of 28) {#changemessageflags_1}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно удалить |

---

## ChangeMessageFlags (2 of 28) {#changemessageflags_2}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно удалить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (3 of 28) {#changemessageflags_3}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Флаги, которые нужно удалить |

---

## ChangeMessageFlags (4 of 28) {#changemessageflags_4}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Флаги, которые нужно удалить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (5 of 28) {#changemessageflags_5}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно удалить |

---

## ChangeMessageFlags (6 of 28) {#changemessageflags_6}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| флаги | Флаги, которые нужно удалить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (7 of 28) {#changemessageflags_7}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Флаги, которые нужно удалить |

---

## ChangeMessageFlags (8 of 28) {#changemessageflags_8}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| флаги | Флаги, которые нужно удалить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (9 of 28) {#changemessageflags_9}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Флаги, которые нужно удалить |

---

## ChangeMessageFlags (10 of 28) {#changemessageflags_10}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Флаги, которые нужно удалить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (11 of 28) {#changemessageflags_11}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Флаги, которые нужно изменить |

---

## ChangeMessageFlags (12 of 28) {#changemessageflags_12}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (13 of 28) {#changemessageflags_13}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Флаги, которые нужно изменить |

---

## ChangeMessageFlags (14 of 28) {#changemessageflags_14}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (15 of 28) {#changemessageflags_15}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Флаги, которые нужно изменить |

---

## ChangeMessageFlags (16 of 28) {#changemessageflags_16}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (17 of 28) {#changemessageflags_17}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |
| флаги | Флаги, которые нужно изменить |

---

## ChangeMessageFlags (18 of 28) {#changemessageflags_18}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (19 of 28) {#changemessageflags_19}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Флаги, которые нужно удалить |

---

## ChangeMessageFlags (20 of 28) {#changemessageflags_20}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| флаги | Флаги, которые нужно удалить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (21 of 28) {#changemessageflags_21}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Флаги, которые нужно изменить |

---

## ChangeMessageFlags (22 of 28) {#changemessageflags_22}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (23 of 28) {#changemessageflags_23}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Флаги, которые нужно изменить |

---

## ChangeMessageFlags (24 of 28) {#changemessageflags_24}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (25 of 28) {#changemessageflags_25}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Флаги, которые нужно изменить |

---

## ChangeMessageFlags (26 of 28) {#changemessageflags_26}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::String startUid, System::String endUid, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## ChangeMessageFlags (27 of 28) {#changemessageflags_27}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |
| флаги | Флаги, которые нужно изменить |

---

## ChangeMessageFlags (28 of 28) {#changemessageflags_28}

Изменяет флаги сообщения

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ChangeMessageFlags(System::String uniqueId, System::SharedPtr < ImapMessageFlags > flags, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |
| флаги | Флаги, которые нужно изменить |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

