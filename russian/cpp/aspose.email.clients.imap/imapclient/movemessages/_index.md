---
title: "Aspose::Email::Clients::Imap::ImapClient::MoveMessages метод"
linktitle: "MoveMessages"
articleTitle: "MoveMessages"
second_title: "Aspose.Email for C++"
description: "Перемещает сообщение"
type: docs
weight: 1650
url: /ru/cpp/aspose.email.clients.imap/imapclient/movemessages/
---

## MoveMessages (1 of 20) {#movemessages_1}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(int32_t startSequence, int32_t endSequence, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## MoveMessages (2 of 20) {#movemessages_2}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(int32_t startSequence, int32_t endSequence, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## MoveMessages (3 of 20) {#movemessages_3}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## MoveMessages (4 of 20) {#movemessages_4}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## MoveMessages (5 of 20) {#movemessages_5}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## MoveMessages (6 of 20) {#movemessages_6}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## MoveMessages (7 of 20) {#movemessages_7}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## MoveMessages (8 of 20) {#movemessages_8}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## MoveMessages (9 of 20) {#movemessages_9}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## MoveMessages (10 of 20) {#movemessages_10}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## MoveMessages (11 of 20) {#movemessages_11}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## MoveMessages (12 of 20) {#movemessages_12}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## MoveMessages (13 of 20) {#movemessages_13}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## MoveMessages (14 of 20) {#movemessages_14}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## MoveMessages (15 of 20) {#movemessages_15}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## MoveMessages (16 of 20) {#movemessages_16}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## MoveMessages (17 of 20) {#movemessages_17}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## MoveMessages (18 of 20) {#movemessages_18}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## MoveMessages (19 of 20) {#movemessages_19}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::String startUid, System::String endUid, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## MoveMessages (20 of 20) {#movemessages_20}

Перемещает сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
MoveMessages(System::String startUid, System::String endUid, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

