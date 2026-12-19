---
title: "Aspose::Email::Clients::Imap::ImapClient::DeleteMessage метод"
linktitle: "DeleteMessage"
articleTitle: "DeleteMessage"
second_title: "Aspose.Email for C++"
description: "Помечает сообщение с указанным номером последовательности как удалённое."
type: docs
weight: 600
url: /ru/cpp/aspose.email.clients.imap/imapclient/deletemessage/
---

## DeleteMessage (1 of 12) {#deletemessage_1}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |

---

## DeleteMessage (2 of 12) {#deletemessage_2}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(int32_t sequenceNumber, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessage (3 of 12) {#deletemessage_3}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |

---

## DeleteMessage (4 of 12) {#deletemessage_4}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessage (5 of 12) {#deletemessage_5}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |

---

## DeleteMessage (6 of 12) {#deletemessage_6}

Помечает сообщение с указанным уникальным идентификатором как удалённое и фиксирует удаления, если пользователь указывает это. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessage (7 of 12) {#deletemessage_7}

Помечает сообщение с указанным уникальным идентификатором как удалённое

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessage (8 of 12) {#deletemessage_8}

Помечает сообщение с указанным уникальным идентификатором как удалённое и фиксирует удаления, если пользователь указывает это. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, int64_t modificationSequence, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessage (9 of 12) {#deletemessage_9}

Помечает сообщение с указанным номером последовательности как удалённое.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |

---

## DeleteMessage (10 of 12) {#deletemessage_10}

Помечает сообщение с указанным уникальным идентификатором как удалённое и фиксирует удаления, если пользователь указывает это. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::String uniqueId, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

---

## DeleteMessage (11 of 12) {#deletemessage_11}

Помечает сообщение с указанным уникальным идентификатором как удалённое

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::String uniqueId, int64_t modificationSequence)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |

---

## DeleteMessage (12 of 12) {#deletemessage_12}

Помечает сообщение с указанным уникальным идентификатором как удалённое и фиксирует удаления, если пользователь указывает это. Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
DeleteMessage(System::String uniqueId, int64_t modificationSequence, bool commitNow)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |
| modificationSequence | Последовательность модификаций. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc7162 |
| commitNow | Определяет, должно ли сообщение быть зафиксировано сразу. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |

