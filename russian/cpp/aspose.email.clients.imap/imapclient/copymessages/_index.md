---
title: "Aspose::Email::Clients::Imap::ImapClient::CopyMessages метод"
linktitle: "CopyMessages"
articleTitle: "CopyMessages"
second_title: "Aspose.Email for C++"
description: "Копировать сообщения."
type: docs
weight: 570
url: /ru/cpp/aspose.email.clients.imap/imapclient/copymessages/
---

## CopyMessages (1 of 11) {#copymessages_1}

Копировать сообщения.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(int32_t startSequence, int32_t endSequence, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## CopyMessages (2 of 11) {#copymessages_2}

Скопировать сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::SharedPtr < IConnection > connection, int32_t startSequence, int32_t endSequence, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startSequence | Начальный номер последовательности списка сообщений |
| endSequence | Конечный номер последовательности списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## CopyMessages (3 of 11) {#copymessages_3}

Скопировать сообщение

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## CopyMessages (4 of 11) {#copymessages_4}

Копировать сообщения.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## CopyMessages (5 of 11) {#copymessages_5}

Копировать сообщения.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## CopyMessages (6 of 11) {#copymessages_6}

Копировать сообщения.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## CopyMessages (7 of 11) {#copymessages_7}

Копировать сообщения.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## CopyMessages (8 of 11) {#copymessages_8}

Копировать сообщения.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceSet, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| sequenceSet | Набор номеров последовательностей для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## CopyMessages (9 of 11) {#copymessages_9}

Копировать сообщения.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfoSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| messageInfoSet | Набор ImapMessageInfo |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## CopyMessages (10 of 11) {#copymessages_10}

Копировать сообщения.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор UID для сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## CopyMessages (11 of 11) {#copymessages_11}

Копировать сообщения.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CopyMessages(System::String startUid, System::String endUid, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |
| folderName | Имя папки, в которую будет перемещено сообщение |

