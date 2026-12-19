---
title: "Aspose::Email::Clients::Imap::ImapClient::DeleteMessages метод"
linktitle: "DeleteMessages"
articleTitle: "DeleteMessages"
second_title: "Aspose.Email for C++"
description: "Помечает сообщение с указанным номером последовательности как удалённое."
type: docs
weight: 610
url: /ru/cpp/aspose.email.clients.imap/imapclient/deletemessages/
---

## DeleteMessages (1 of 32) {#deletemessages_1}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(int32_t startSequence, int32_t endSequence)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |

---

## DeleteMessages (2 of 32) {#deletemessages_2}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(int32_t startSequence, int32_t endSequence, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (3 of 32) {#deletemessages_3}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |

---

## DeleteMessages (4 of 32) {#deletemessages_4}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (5 of 32) {#deletemessages_5}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |

---

## DeleteMessages (6 of 32) {#deletemessages_6}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (7 of 32) {#deletemessages_7}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo для удаления |

---

## DeleteMessages (8 of 32) {#deletemessages_8}

Помечает сообщение с указанным уникальным идентификатором как удалённое и фиксирует удаления, если пользователь указывает это. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (9 of 32) {#deletemessages_9}

Помечает сообщение с указанным уникальным идентификатором как удалённое

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (10 of 32) {#deletemessages_10}

Помечает сообщение с указанным уникальным идентификатором как удалённое и фиксирует удаления, если пользователь указывает это. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (11 of 32) {#deletemessages_11}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |

---

## DeleteMessages (12 of 32) {#deletemessages_12}

Помечает сообщение с указанным уникальным идентификатором как удалённое и фиксирует удаления, если пользователь указывает это. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (13 of 32) {#deletemessages_13}

Помечает сообщение с указанным уникальным идентификатором как удалённое

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (14 of 32) {#deletemessages_14}

Помечает сообщение с указанным уникальным идентификатором как удалённое и фиксирует удаления, если пользователь указывает это. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (15 of 32) {#deletemessages_15}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |

---

## DeleteMessages (16 of 32) {#deletemessages_16}

Помечает сообщение с указанным уникальным идентификатором как удалённое и фиксирует удаления, если пользователь указывает это. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (17 of 32) {#deletemessages_17}

Помечает сообщение с указанным уникальным идентификатором как удалённое

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (18 of 32) {#deletemessages_18}

Помечает сообщение с указанным уникальным идентификатором как удалённое и фиксирует удаления, если пользователь указывает это. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, int64_t modificationSequence, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (19 of 32) {#deletemessages_19}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |

---

## DeleteMessages (20 of 32) {#deletemessages_20}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (21 of 32) {#deletemessages_21}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo для удаления |

---

## DeleteMessages (22 of 32) {#deletemessages_22}

Помечает сообщение с указанным уникальным идентификатором как удалённое и фиксирует удаления, если пользователь указывает это. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (23 of 32) {#deletemessages_23}

Помечает сообщение с указанным уникальным идентификатором как удалённое

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (24 of 32) {#deletemessages_24}

Помечает сообщение с указанным уникальным идентификатором как удалённое и фиксирует удаления, если пользователь указывает это. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, int64_t modificationSequence, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo для удаления |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (25 of 32) {#deletemessages_25}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |

---

## DeleteMessages (26 of 32) {#deletemessages_26}

Помечает сообщение с указанным уникальным идентификатором как удалённое и фиксирует удаления, если пользователь указывает это. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (27 of 32) {#deletemessages_27}

Помечает сообщение с указанным уникальным идентификатором как удалённое

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (28 of 32) {#deletemessages_28}

Помечает сообщение с указанным уникальным идентификатором как удалённое и фиксирует удаления, если пользователь указывает это. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, int64_t modificationSequence, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (29 of 32) {#deletemessages_29}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::String startUid, System::String endUid)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |

---

## DeleteMessages (30 of 32) {#deletemessages_30}

Помечает сообщение с указанным уникальным идентификатором как удалённое и фиксирует удаления, если пользователь указывает это. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::String startUid, System::String endUid, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessages (31 of 32) {#deletemessages_31}

Помечает сообщение с указанным уникальным идентификатором как удалённое

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::String startUid, System::String endUid, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessages (32 of 32) {#deletemessages_32}

Помечает сообщение с указанным уникальным идентификатором как удалённое и фиксирует удаления, если пользователь указывает это. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessages(System::String startUid, System::String endUid, int64_t modificationSequence, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

